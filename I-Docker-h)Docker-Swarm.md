## What is Docker Swarm?

Docker swarm enables cluster of containers. 

Requires worker nodes to be attached to the docker manager. This enables high availability (ha) of services

For example, three nginx containers as a service

![](https://github.com/sirokode/code4/blob/main/services-diagram-nginx.png)

By default swarm is  not initiated/started, you need to start by running init

## Is Swarm available?

`docker info` or

`docker info | grep swarm`

## Starting swarm

`docker swarm init`

## Nodes join swarm

Copy the init message to each node to make it join the swarm

The format is

`docker swarm join --token <manager-or-worker-token>`

In case the init message is no longer available, you can find the tokens.

## Find join tokens

### Worker tokens

`docker swarm join-token worker` 

### Manager tokens

`docker swarm join-token manager`

When joining as a manager, you can specify the port the node will listen to connections on by adding address flag

`--listen-addr value`

The node will listen for inbound swarm manager traffic on this address if the node is a manager. 

The default(if unspecified) is to listen on 0.0.0.0:2377

## Manager node

In simple cases, 1 manager is ok, but a cluster may have 3-7 managers. The larger number, 7, is recommended.

The leader node is one of the manager nodes that control the cluster. The leader node makes all of the swarm management and task orchestration decisions for the swarm. If the leader node becomes unavailable (eg due to an outage or failure), a new leader node can be elected from among the managers using the Raft consensus algorithm.

![](https://github.com/sirokode/code4/blob/main/swarm-diagram.png)

### Leave a Swarm

A worker node leaves by

`docker swarm leave`

Manager can also leave swarm, but if add --force flag, all state is lost

`docker swarm leave --force`

## Docker Services

Docker containers on swarm are called services

You typically  specify how many instances of containers are running at any one time.

### Start a docker service

To create a service named svc1, with five initial containers (replicas), listening at port 1234 on the host VM:

` docker service create --name svc1 --replicas 5 -p 1234:80 nginx `

### Check for services

`docker service ls`

### check where the replicas of a service are running

`docker service ps svc1`

### check what is running on a node( including manager node)

Issue docker ps on the node

` docker ps`

### What happens when the node container dies?

Try deleting a container in one node and check whether the desired state is still maintained

### Remove a service

`docker service rm svc1`

## Scale services

Scale means changing the number of containers made available to maintain he service.

You scale up or down

`docker service scale svc1=3`
`docker service scale svc1=10`








