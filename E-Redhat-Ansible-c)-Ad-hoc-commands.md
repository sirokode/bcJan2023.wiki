## Ad hoc commands

Ad hoc commands are a quick way to run a single command on a remote host.

Useful for quick tasks, but always better to use long-living playbooks. 

To see how a module is used, consult the ansible docs at [docs.ansible.com](http://docs.ansible.com/)

## Examples

### Are these group of servers up?
`ansible prod -m ping`

### State of Server
`ansible all –a "uptime" `

`ansible all –a "free –m" `


### Create a directory

`ansible test -m ansible.builtin.file -a "dest=/path/to/c mode=755 owner=apollo group=groupx state=directory"`

### Copy files
`ansible test -m ansible.builtin.copy -a "src=/etc/hosts dest=/tmp/hosts"`

### Reboot
`ansible atlanta -a "/sbin/reboot" `

`ansible atlanta -a "/sbin/reboot" -f 10 -u username --become`

Optionally, can ask for become password with --ask-become-pass

### Find State of service
`ansible webservers -m ansible.builtin.service -a "name=httpd state=started" `

## Typically used to
1. Copy files
1. Manage user accounts
1. Check server stati
1. Reboot servers
1. Deploy apps

