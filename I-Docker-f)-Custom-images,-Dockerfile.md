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

`docker build -t mynginx:1 .`

## Examples

### Tomcat app 1

`FROM tomcat`

`COPY sampleapp.war /usr/local/tomcat/webapps/`

`EXPOSE 8080`

`ENTRYPOINT ["catalina.sh", "run"]`

### Tomcat app 2

#### Step 1
Obtain the app, eg clone https://github.com/sirokode/DevOpsClassCodes

#### Step 2
Update Dockerfile or (dockerfile_sampleapp) if needed

#### Step 3

Locate where war file is 
/root/DevOpsClassCodes/src/test/resources/

#### Step 4

Build with -f, point to resources 

`docker build -t aploapp:v1 -f dockerfile_sampleapp /root/DevOpsClassCodes/src/test/resources `

`docker run -d -P aploapp:v1`
