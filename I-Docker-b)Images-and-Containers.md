## Images

`docker images`

`docker pull ubuntu/apache2`

## Docker hub

Repo of docker images

If there is an error in your image pull, check on [Docker Hub Container Image Library | App Containerization](http://dockerhub.com/)  what the actual name is

## Remove

`docker images`

`docker rmi httpd`

Or supply the image id, which is preferred in most cases

## Container

A container is a running image

`docker run -d -P httpd`

`docker ps -a`

can give it a runtime name

`docker run --name mycontainer -d -P nginx`

## Manager containers

## List containers

You can list only running or all

`docker ps `

`docker ps -a`

The full(other) command is

` docker container ls`

`docker container ls -a`

### Stop container

`docker ps -a `

`docker stop image-id`

If it is a named container can stop it by name

`docker stop mycontainer`

### Forcefully remove

`docker rm container-id`

`docker rm -f container-id`

Remove multiple containers

NB: use of backticks
`docker rm -f 'docker ps -aq' `

Can also do

`sudo docker kill $(docker ps -q)`

## Prune (carefull)

You can remove **ALL** non-active containers by prune

`docker container prune`

Can also prune images

`docker image prune`




