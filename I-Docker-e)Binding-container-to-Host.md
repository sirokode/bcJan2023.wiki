## Why bind

Typically, for non custom containers, the content for the container is available on the host

## Nginx example

Nginx webserver has both content and config settings that typically is updated to make it useful

How do you update the nginx content and config in a container?

That is, how do you control content(or config) served by the container?

There are three main ways, 

1. Copy content initialization with Dockerfile (best)
1. Map container content to host (ok)
1. Manage within container (worst)

## Method 3 (Worst)

Exec into the container and update the image contents

` docker exec -it <cont-in> bash`

Look for folder **/usr/share/nginx/html**, and update it

## Method 2: Map container content to host content

Nginx container content located at /usr/share/nginx/html and configs located at /etc/nginx. 

To do so, 1)create similar content on the host and 2) do a mapping

Here is an example, single line of code

`docker run --name mynginx2 `
`--mount type=bind source=/var/www,target=/usr/share/nginx/html,readonly `
`--mount type=bind,source=/var/nginx/conf,target=/etc/nginx/conf,readonly `
`-p 80:80 -d nginx`
