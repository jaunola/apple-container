# How to use MacOS container 

## Installation

Apple Containers need rosetta.

```
softwareupdate --install-rosetta
``` 

Download from github releases page (https://github.com/apple/container/releases/tag/1.1.0)

## System start stop

```
container s stop
container s start
container s status
```

## Build Fedora base image

Fedora base is missing systemd which's needed for container machine.

```
cd fedora
container build -t localhost/fedora:44 .
```


## Start container machine

After building the fedora, create machine:

```
container m create --set-default -n fedora localhost/fedora:44
```

## DNS

Create TLD "machine" as root user:

```
sudo container s dns create machine
```

To make DNS work for containers too (otherwise it only works for machines), edit the config:

```
mkdir -p ~/.config/container
cat <<EOF >~/.config/container/config.toml
[dns]
domain = "machine"
EOF
```

Containers and machines are now going to have hostnames `<hostname>.machine.`.

## Postgres and valkey containers

For postgres it's useful to have persistent volume:
```
container volume create pgvol
```

And then just create containers. The `-d` to run container in background. Ports are not published but are accessible
through their hostnames, ie. `pg:5432` or `pg.machine:5432`.
```
container run -d --rm --name pg -v pgvol:/var/lib/postgresql -e POSTGRES_PASSWORD=foobar123 postgres:18-alpine
container run -d --rm --name valkey valkey/valkey:8
```

## Localstack container

Localstack container for s3 emulation. The `-p` causes container port to be opened on localhost.

```
container run -d --rm --name localstack -p 4566:4566 -e services=s3 gresau/localstack-persist:4
```

## Misc

List containers and machines

```
container ls
container m ls
```

Remove them

```
container rm foo
container m rm foo
```

