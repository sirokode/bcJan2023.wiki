## Start a container
You can specify the port to access the container application

`docker run -d -p 80:80 nginx --name mynginx`

## View logs

`docker ps -a`

`docker logs -f container-id`

### view logs of stopped container

`docker ps -a`

Stop the container

`docker logs -f container-name` 

## Exec into the container

`docker ps -a`

`docker exec -it container-id bash`


You get into the container and may execute bash commands

1. Note that the usual, such as vi, may not be there, so you may have to install it- but why?
1. To quit the container:
1. hit control pq

