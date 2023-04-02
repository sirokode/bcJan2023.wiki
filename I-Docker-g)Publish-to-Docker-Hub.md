## Docker hub

The most popular image repo

Amazon and others also have image repos

1. AWS ECR
1. GCP Container Registry
1. Azure Container registry Repository

### Login to docker hub

Assume have an account

` docker login`

`docker logout`

### Tag and Push

Once created custom image, can publish to docker hub

`docker tag myapp:version mcowiti/myapp:version`

`docker push mcowiti/myapp:version`

### The workflow

1. Locate application
1. Build an image ( bundle it with a base image of the app server, eg tomcat)
1. Tag and push
1. Run a container(deploy the app)

### Example

Here is an example where source code is in github

1. `git clone https://github.com/sirokode/DevOpsClassCodes`
1. `docker build -t sampleapp:1.0 -f dockerfile_sampleapp /home/ubuntu/sampleapp/DevOpsClassCodes/src/test/resources`
1. `docker tag app:1 mcowiti/app:1` ` docker push mcowiti/app:1`
1. `docker run -d -p 80:8080 --name mytomcatapp mcowiti/app:1`





