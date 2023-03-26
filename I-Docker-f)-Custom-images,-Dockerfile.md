The best way to run containers is via custom images

You start from a based image( template), update it to you needs, and run that custom image.

## Dockerfile

The default way to do this is with a Dockerfile

You create the file, add instructions. Typically instructions are

* FROM
* COPY
* RUN
* CMD

## Nginx custom image

`FROM nginx:latest`

`COPY ./index.html /usr/share/nginx/html/index.html`

### Build the image

`docker built -t mynginx:1 .`
