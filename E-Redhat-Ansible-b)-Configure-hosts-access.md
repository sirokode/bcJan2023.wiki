## Create 2 nodes

* create 2 EC instances
* install users on nodes ( check that user exists on nodes. how?)

## Configure ansible


Asnisble installed at? How do you check? 

There are two configuration files.

* hosts
* ansible.cfg

### ansible.cfg

In file ansible.cfg, update to disable SSH key checking

`[defaults]`

`host_key_checking = false`

### hosts, simple setup

In the hosts file, you list the nodes and the role they play

There is no space between group/role and the host IP

`[test]`

`IP`

`[prod]`

`IP`

### Test connection

Test ping nodes: 

`ansible all –m ping​`

Test ping with –u option: 

`anisble all –m ping –u apollo –k`


### hosts v2

In the hosts file, define/add groups as needed, the nodes IP and credentials.

`[test]`

`IP ansible_ssh_user=worker ansible_ssh_pass=Password1`

`[prod]`

`IP ansible_ssh_user=worker ansible_ssh_pass=Password1`

### Test connection v2

Test ping nodes: 

`ansible all –m ping​`

`anisble all –m ping –u apollo –k`

`ansible all –m ping​`

