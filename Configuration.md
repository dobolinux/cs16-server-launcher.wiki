## Environment variables

* `TZ` : The timezone assigned to the container (default `UTC`)
* `PUID` : The timezone assigned to the container (default `1000`)
* `PGID` : The timezone assigned to the container (default `1000`)
* `SSMTP_HOST` : SMTP server host
* `SSMTP_PORT` : SMTP server port (default `25`)
* `SSMTP_HOSTNAME` : Full hostname (default `$(hostname -f)`)
* `SSMTP_USER` : SMTP username
* `SSMTP_PASSWORD` : SMTP password
* `SSMTP_TLS` : SSL/TLS (default `NO`)

And also the following environment variables to edit the cs 1.6 Server Launcher [configuration](https://github.com/dobolinux/cs16-server-launcher/wiki/Configuration) :

* `GSLT`
* `STEAM_LOGIN` (default `anonymous`)
* `STEAM_PASSWORD` (default `anonymous`)
* `UPDATE_EMAIL`
* `UPDATE_RETRY` (default `3`)
* `CLEAR_DOWNLOAD_CACHE` (default `0`)
* `API_AUTHORIZATION_KEY`
* `MAXPLAYERS` (default `12`)
* `TICKRATE` (default `64`)
* `EXTRAPARAMS` (default `+map de_inferno`)

## Volumes

* `/opt/steamcmd` : CS 1.6 root folder
* `/opt/steamcmd/games/cs16` : Steam folder for logs, appcache, etc...

## Ports

* `27015 27015/udp` : cs 1.6 server port

### Command line

You can also use the following minimal command :

### Linux
```bash
$ docker run \ 
    -it \
    --name cs16-server \
    --restart on-failure \
    --env-file ./cs16-server-launcher.env \
    -v /opt/steamcmd:/opt/steamcmd \
    -p 27015:27015/udp \
    dobolinux/cs16-server-launcher:latest \
    cs16-server-launcher start
```
### Windows
```bash
> docker run \ 
    -it \
    --name cs16-server \
    --restart on-failure \
    --env-file ./cs16-server-launcher.env \
    -v c:\steamcmd:/opt/steamcmd \
    -p 27015:27015/udp \
    dobolinux/cs16-server-launcher:latest \
    cs16-server-launcher start
```