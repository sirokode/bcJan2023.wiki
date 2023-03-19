## Install

See github for full script

sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

sudo apt-get update

sudo apt-get install -y docker-ce docker-ce-cli containerd.io

## Check version

## Architecture

Client <-> Daemon <-> Registry

See the diagram for better details


`docker version`

## Check status

Docker runs as a service on the host, 

`service docker status`

## Location

`/var/lib/docker`

## Architecture

Docker client <-> Docker Daemon <-> Dcoker Registry