# Build for Linux.

A script of install Docker CE:
```
$ curl -fsSL https://get.docker.com | bash
```
Clone repo:

```
$ git clone https://github.com/dobolinux/cs16-server-launcher.git
```
Enter in folder:

```
$ cd cs16-server-launcher
```

Build image from Docker:

```
$ docker build --no-cache --build-arg BUILD_DATE=`date -u +"%d-%m-%YT%H:%M:%SZ"` -build-arg VERSION=1.1 -t cs16-server-launcher .
```

Run Docker container:

```
$ docker run -it --name cs16-server --restart on-failure --env-file ./cs16-server-launcher.env -v /opt/steamcmd:/opt/steamcmd -p 27015:27015/udp cs16-server-launcher cs16-server-launcher start
```

# Build for Windows.

Install Docker for Windows

Clone repo:

```
> git clone https://github.com/dobolinux/cs16-server-launcher.git
```
Enter in folder:

```
> cd cs16-server-launcher
```

Set Date:
```
> set datetimef=%date:~-4%_%date:~3,2%_%date:~0,2%__%time:~0,2%_%time:~3,2%_%time:~6,2%
```

Build image from Docker:

```
> docker build --no-cache --build-arg BUILD_DATE=%datetimef% -build-arg VERSION=1.1 -t cs16-server-launcher .
```

Run Docker container:

```
> docker run -it --name cs16-server --restart on-failure --env-file ./cs16-server-launcher.env -v /opt/steamcmd:/opt/steamcmd -p 27015:27015/udp cs16-server-launcher cs16-server-launcher start
```