## Volumes

Once container is removed, any data it produced is lost

Volumes used to

1. To retain/persist container info, logs
1. Exchange info with host machine, eg logs

## Add/inspect a volume

` docker volume create vol1`

` docker inspect volume vol1`

## Attaching to container

The format -v [host vol]:[container location]

### Method 1

This is the usual method

`docker run -d -P -v vol2:/usr/local/tomcat/logs tomcat`

### Method 2

Anonymous volume.

Map the folder within a container to some folder on the host

`docker run -d -v /opt/vols:/usr/local/tomcat/logs tomcat`

## Remove

`docker volume rm vol2`
