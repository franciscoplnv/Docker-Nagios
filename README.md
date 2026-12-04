**English** | [Español](README.es.md)

# Docker-Nagios

Docker image for Nagios Core running on Ubuntu 24.04 LTS with NagiosGraph & NRPE.

This is a fork of [JasonRivers/Docker-Nagios](https://github.com/JasonRivers/Docker-Nagios). All the credit for
the image goes to Jason Rivers and its contributors; this fork only keeps a few changes on top of it (see
[Differences from upstream](#differences-from-upstream)) and publishes the result as
[`franciscolnv/nagios-plnv`](https://hub.docker.com/r/franciscolnv/nagios-plnv) on Docker Hub.

| Product | Version |
| ------- | ------- |
| Nagios Core | 4.5.14 |
| Nagios Plugins | 2.5 |
| NRPE | 4.1.3 |
| NCPA | 3.3.1 |
| NSCA | 2.10.3 |
| NagiosTV | 0.9.8 |

## Differences from upstream

| Change | Why |
| ------ | --- |
| Nagios Core 4.5.14 instead of 4.5.12 | Latest Core release, with security and stability fixes |
| `libmariadb-dev-compat` added to the build packages | On Ubuntu 24.04 `libmariadb-dev` does not ship `mysql_config`, so the plugins' `configure` silently skips `check_mysql` and `check_mysql_query` (it only prints a warning). With this package both plugins are built again |
| Postfix uses `NAGIOS_FQDN` as `myhostname` (and writes it to `/etc/hostname`) | Upstream uses the container hostname, a random ID, which mail servers reject or score as spam in the `HELO` |
| OCI labels instead of `MAINTAINER` | `MAINTAINER` is deprecated |
| The `.swp` files committed upstream are removed | They are vim swap files |

## Tags

| Tag | Content |
| --- | ------- |
| `v2` | Nagios Core 4.5.14 on Ubuntu 24.04 |
| `4.5.14` | Same image as `v2`, named after the exact Nagios version |
| `latest` | The last published image |
| `v1` | Nagios Core 4.4.8 on Ubuntu 20.04 (upstream as of November 2022). Kept for rollback only: Ubuntu 20.04 is out of standard support |

## Configurations

Nagios configuration lives in `/opt/nagios/etc`.
NagiosGraph configuration lives in `/opt/nagiosgraph/etc`.

## Install

```sh
docker pull franciscolnv/nagios-plnv:v2
```

## Running

Run with the example configuration with the following:

```sh
docker run --name nagios4 -p 0.0.0.0:8080:80 franciscolnv/nagios-plnv:v2
```

Alternatively you can use external Nagios configuration & log data with the following:

```sh
docker run --name nagios4  \
  -v /path-to-nagios/etc/:/opt/nagios/etc/ \
  -v /path-to-nagios/var:/opt/nagios/var/ \
  -v /path-to-custom-plugins:/opt/Custom-Nagios-Plugins \
  -v /path-to-nagiosgraph-var:/opt/nagiosgraph/var \
  -v /path-to-nagiosgraph-etc:/opt/nagiosgraph/etc \
  -p 0.0.0.0:8080:80 franciscolnv/nagios-plnv:v2
```

Note: The path for the custom plugins will be `/opt/Custom-Nagios-Plugins`, you will need to reference this
directory in your configuration scripts. Plugins placed anywhere else that is not a volume are lost when the
container is recreated.

There are a number of environment variables that you can use to adjust the behaviour of the container:

| Environment Variable | Description |
|--------|--------|
| MAIL_RELAY_HOST | Set Postfix relayhost |
| MAIL_INET_PROTOCOLS | set the inet_protocols in postfix |
| NAGIOS_FQDN | set the server Fully Qualified Domain Name in postfix |
| NAGIOS_TIMEZONE | set the timezone of the server |

For best results your Nagios image should have access to both IPv4 & IPv6 networks.

### Credentials

The default credentials for the web interface is `nagiosadmin` / `nagios`. Change them before exposing the web
interface.

## Upgrading from `v1`

The configuration in the volumes is kept, but check it before switching:

1. Validate your current configuration with the new image, without starting Nagios:
   ```sh
   docker run --rm --entrypoint /opt/nagios/bin/nagios \
     -v /path-to-nagios/etc/:/opt/nagios/etc/ \
     -v /path-to-custom-plugins:/opt/Custom-Nagios-Plugins \
     franciscolnv/nagios-plnv:v2 -v /opt/nagios/etc/nagios.cfg
   ```
2. Check that every `command_line` points to a file that exists in the new image. A configuration can be valid
   and still call a plugin that is no longer there: Nagios only notices when the check runs.
3. Anything configured inside the container and not in a volume (for example Postfix relay settings) is lost
   when the container is recreated and has to be applied again.
4. **The `nagios` user has a different uid/gid in each image** (`999:1000` in `v1`, `997:1001` in `v2`), so the
   files already in the volumes belong to the wrong user and Nagios does not start (`qh: Failed to init socket
   ... Permission denied`, `Unable to write to check_result_path`). Compare them with
   `docker run --rm --entrypoint id franciscolnv/nagios-plnv:v1 nagios` (and `:v2`), and after the switch fix
   them inside the new container:
   ```sh
   docker exec nagios sh -c 'find /opt/nagios/var /opt/nagios/etc -uid 999 -exec chown -h nagios {} + ;
                             find /opt/nagios/var /opt/nagios/etc -gid 1000 -exec chgrp -h nagios {} +'
   docker exec nagios sv restart nagios
   ```
   Going back to `v1` needs the opposite change. A reverse proxy in front of Nagios may also keep the old
   container's IP: reload it.
5. **Stale recoveries.** Nagios 4.5 sends a recovery notification on the first OK check of every host or service
   that is OK but is still marked as notified in `retention.dat`: `current_notification_number` above 0 **or** any
   `notified_on_*=1` (`notified_on_critical`, `_warning`, `_unknown`, `_down`, `_unreachable`). Resetting only the
   counter is not enough. Older versions could leave those behind (problems that recovered as `SOFT`), sometimes
   for months, so the first start can send hundreds of "OK" notifications. Before starting `v2` for the first
   time, with Nagios stopped, reset both in a copy of the retention file:
   ```sh
   cp retention.dat retention.dat.bak
   awk '
   /^(host|service) \{$/ { inb = 1; n = 0; ok = 0 }
   inb { L[++n] = $0
         if ($0 ~ /^[ \t]*current_state=0$/) ok = 1
         if ($0 == "}") {
           for (i = 1; i <= n; i++) { l = L[i]
             if (ok && l ~ /^[ \t]*current_notification_number=[0-9]+$/) sub(/=[0-9]+$/, "=0", l)
             else if (ok && l ~ /^[ \t]*notified_on_[a-z]+=1$/) sub(/=1$/, "=0", l)
             print l }
           inb = 0 }
         next }
   { print }' retention.dat.bak > retention.dat
   diff retention.dat.bak retention.dat | grep '^>' | sort | uniq -c    # what was reset
   ```
   Only hosts and services in OK are touched: open problems keep notifying as before.

## Publishing to Docker Hub

The workflow [`.github/workflows/docker-hub.yml`](.github/workflows/docker-hub.yml) builds the image, tests it
(the sample configuration must validate with 0 errors and the plugins used in production must exist) and
pushes it. It runs **only** when a git tag starting with `v` is pushed, or by hand from the Actions tab; a
normal branch push publishes nothing.

```sh
git tag -a v2 -m "v2"
git push origin refs/tags/v2   # publishes :v2, :<nagios version> and :latest
```

Use `refs/tags/...`: while a branch with the same name exists, `git push origin v2` is ambiguous and fails.

To publish again under a tag that already exists, run the workflow by hand from the Actions tab.

It needs two repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (a Docker Hub personal access
token with Read & Write permission).

## Keeping the fork up to date

```sh
git remote add upstream https://github.com/JasonRivers/Docker-Nagios.git
git fetch upstream
git merge upstream/master
```

## Extra Plugins

* Nagios nrpe [<http://exchange.nagios.org/directory/Addons/Monitoring-Agents/NRPE--2D-Nagios-Remote-Plugin-Executor/details>]
* Nagiosgraph [<http://exchange.nagios.org/directory/Addons/Graphing-and-Trending/nagiosgraph/details>]
* JR-Nagios-Plugins -  custom plugins from Jason Rivers [<https://github.com/JasonRivers/nagios-plugins>]
* WL-Nagios-Plugins -  custom plugins from William Leibzon [<https://github.com/willixix/WL-NagiosPlugins>]
* JE-Nagios-Plugins -  custom plugins from Justin Ellison [<https://github.com/justintime/nagios-plugins>]
* DF-Nagios-Plugins - custom pluging for MSSQL monitoring from Dan Fruehauf [<https://github.com/danfruehauf/nagios-plugins>]
* check-mqtt - custom plugin for mqtt monitoring from Jan-Piet Mens [<https://github.com/jpmens/check-mqtt.git>]
