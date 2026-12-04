[English](README.md) | **Español**

# Docker-Nagios

Imagen de Docker con Nagios Core sobre Ubuntu 24.04 LTS, con NagiosGraph y NRPE.

Es un fork de [JasonRivers/Docker-Nagios](https://github.com/JasonRivers/Docker-Nagios). El mérito de la imagen es
de Jason Rivers y de quienes contribuyen a su proyecto; este fork sólo mantiene unos pocos cambios encima (ver
[Diferencias con el original](#diferencias-con-el-original)) y publica el resultado como
[`franciscolnv/nagios-plnv`](https://hub.docker.com/r/franciscolnv/nagios-plnv) en Docker Hub.

| Producto | Versión |
| -------- | ------- |
| Nagios Core | 4.5.14 |
| Nagios Plugins | 2.5 |
| NRPE | 4.1.3 |
| NCPA | 3.3.1 |
| NSCA | 2.10.3 |
| NagiosTV | 0.9.8 |

## Diferencias con el original

| Cambio | Por qué |
| ------ | ------- |
| Nagios Core 4.5.14 en vez de 4.5.12 | La última versión de Core, con arreglos de seguridad y estabilidad |
| Se añade `libmariadb-dev-compat` a los paquetes de compilación | En Ubuntu 24.04 `libmariadb-dev` no trae `mysql_config`, y el `configure` de los plugins se salta `check_mysql` y `check_mysql_query` sin fallar (sólo deja un aviso). Con este paquete los dos se vuelven a compilar |
| Postfix usa `NAGIOS_FQDN` como `myhostname` (y lo escribe en `/etc/hostname`) | El original usa el nombre del contenedor, un identificador aleatorio, que los servidores de correo rechazan o puntúan como spam en el `HELO` |
| Etiquetas OCI en vez de `MAINTAINER` | `MAINTAINER` está obsoleto |
| Se quitan los ficheros `.swp` que trae el original | Son ficheros temporales de vim |

## Etiquetas

| Etiqueta | Contenido |
| -------- | --------- |
| `v2` | Nagios Core 4.5.14 sobre Ubuntu 24.04 |
| `4.5.14` | La misma imagen que `v2`, con el nombre de la versión exacta de Nagios |
| `latest` | La última publicada |
| `v1` | Nagios Core 4.4.8 sobre Ubuntu 20.04 (el original de noviembre de 2022). Sólo para volver atrás: Ubuntu 20.04 ya no tiene soporte estándar |

## Configuración

La configuración de Nagios está en `/opt/nagios/etc`.
La de NagiosGraph, en `/opt/nagiosgraph/etc`.

## Instalación

```sh
docker pull franciscolnv/nagios-plnv:v2
```

## Arranque

Con la configuración de ejemplo:

```sh
docker run --name nagios4 -p 0.0.0.0:8080:80 franciscolnv/nagios-plnv:v2
```

O con la configuración y los datos fuera del contenedor:

```sh
docker run --name nagios4  \
  -v /ruta-a-nagios/etc/:/opt/nagios/etc/ \
  -v /ruta-a-nagios/var:/opt/nagios/var/ \
  -v /ruta-a-plugins-propios:/opt/Custom-Nagios-Plugins \
  -v /ruta-a-nagiosgraph-var:/opt/nagiosgraph/var \
  -v /ruta-a-nagiosgraph-etc:/opt/nagiosgraph/etc \
  -p 0.0.0.0:8080:80 franciscolnv/nagios-plnv:v2
```

Los plugins propios van en `/opt/Custom-Nagios-Plugins`, y hay que referenciarlos con esa ruta en la
configuración. Un plugin que se ponga en cualquier otro sitio que no sea un volumen se pierde al recrear el
contenedor.

Variables de entorno para ajustar el contenedor:

| Variable | Descripción |
|--------|--------|
| MAIL_RELAY_HOST | El `relayhost` de Postfix |
| MAIL_INET_PROTOCOLS | El `inet_protocols` de Postfix |
| NAGIOS_FQDN | El nombre completo del servidor en Postfix |
| NAGIOS_TIMEZONE | La zona horaria |

Conviene que el contenedor tenga acceso a redes IPv4 e IPv6.

### Credenciales

Las credenciales por defecto de la interfaz web son `nagiosadmin` / `nagios`. Cámbialas antes de publicar la
interfaz.

## Actualizar desde `v1`

La configuración de los volúmenes se conserva, pero hay que comprobarla antes de cambiar:

1. Validar la configuración actual con la imagen nueva, sin arrancar Nagios:
   ```sh
   docker run --rm --entrypoint /opt/nagios/bin/nagios \
     -v /ruta-a-nagios/etc/:/opt/nagios/etc/ \
     -v /ruta-a-plugins-propios:/opt/Custom-Nagios-Plugins \
     franciscolnv/nagios-plnv:v2 -v /opt/nagios/etc/nagios.cfg
   ```
2. Comprobar que cada `command_line` apunta a un fichero que existe en la imagen nueva. Una configuración puede
   validar y aun así llamar a un plugin que ya no está: Nagios sólo se entera al ejecutar el chequeo.
3. Lo que se haya configurado dentro del contenedor y no esté en un volumen (por ejemplo el relay de Postfix) se
   pierde al recrearlo y hay que volver a aplicarlo.
4. **El usuario `nagios` tiene distinto uid/gid en cada imagen** (`999:1000` en `v1`, `997:1001` en `v2`): los
   ficheros que ya están en los volúmenes quedan de otro usuario y Nagios no arranca (`qh: Failed to init socket
   ... Permission denied`, `Unable to write to check_result_path`). Se comparan con
   `docker run --rm --entrypoint id franciscolnv/nagios-plnv:v1 nagios` (y `:v2`), y después del cambio se
   arreglan dentro del contenedor nuevo:
   ```sh
   docker exec nagios sh -c 'find /opt/nagios/var /opt/nagios/etc -uid 999 -exec chown -h nagios {} + ;
                             find /opt/nagios/var /opt/nagios/etc -gid 1000 -exec chgrp -h nagios {} +'
   docker exec nagios sv restart nagios
   ```
   Para volver a `v1` hay que hacer el cambio contrario. Un proxy inverso delante de Nagios puede quedarse además
   con la IP del contenedor viejo: hay que recargarlo.
5. **Recuperaciones atrasadas.** Nagios 4.5 manda el aviso de recuperación en el primer chequeo en OK de todo host
   o servicio que esté en OK pero siga marcado como avisado en `retention.dat`: `current_notification_number`
   mayor que 0 **o** alguna `notified_on_*=1` (`notified_on_critical`, `_warning`, `_unknown`, `_down`,
   `_unreachable`). Poner a cero solo el contador no basta. Las versiones anteriores podían dejar esos restos
   (problemas que se recuperaron como `SOFT`), a veces durante meses, así que el primer arranque puede mandar
   cientos de avisos «OK». Antes de arrancar `v2` por primera vez, con Nagios parado, se ponen a cero las dos
   cosas sobre una copia del fichero:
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
   diff retention.dat.bak retention.dat | grep '^>' | sort | uniq -c    # lo que se ha puesto a cero
   ```
   Solo se tocan los que están en OK: los problemas abiertos siguen avisando como antes.

## Publicar en Docker Hub

El workflow [`.github/workflows/docker-hub.yml`](.github/workflows/docker-hub.yml) construye la imagen, la prueba
(la configuración de ejemplo tiene que validar con 0 errores y tienen que existir los plugins que se usan en
producción) y la sube. Se ejecuta **sólo** al subir una etiqueta de git que empiece por `v`, o a mano desde la
pestaña Actions; un push normal a una rama no publica nada.

```sh
git tag -a v2 -m "v2"
git push origin refs/tags/v2   # publica :v2, :<versión de Nagios> y :latest
```

Se usa `refs/tags/...` porque, mientras exista una rama con el mismo nombre, `git push origin v2` es ambiguo y falla.

Para volver a publicar con una etiqueta que ya existe, lanza el workflow a mano desde la pestaña Actions.

Necesita dos secretos del repositorio: `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` (un token de acceso personal de
Docker Hub con permiso Read & Write).

## Mantener el fork al día

```sh
git remote add upstream https://github.com/JasonRivers/Docker-Nagios.git
git fetch upstream
git merge upstream/master
```

## Plugins adicionales

* Nagios nrpe [<http://exchange.nagios.org/directory/Addons/Monitoring-Agents/NRPE--2D-Nagios-Remote-Plugin-Executor/details>]
* Nagiosgraph [<http://exchange.nagios.org/directory/Addons/Graphing-and-Trending/nagiosgraph/details>]
* JR-Nagios-Plugins - plugins de Jason Rivers [<https://github.com/JasonRivers/nagios-plugins>]
* WL-Nagios-Plugins - plugins de William Leibzon [<https://github.com/willixix/WL-NagiosPlugins>]
* JE-Nagios-Plugins - plugins de Justin Ellison [<https://github.com/justintime/nagios-plugins>]
* DF-Nagios-Plugins - plugin para MSSQL de Dan Fruehauf [<https://github.com/danfruehauf/nagios-plugins>]
* check-mqtt - plugin para MQTT de Jan-Piet Mens [<https://github.com/jpmens/check-mqtt.git>]
