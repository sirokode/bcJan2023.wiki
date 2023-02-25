## Playbooks

Way to code ansible tasks in a permanent reproducible way

To write playbooks, consult ansible documentations at [docs.ansible.com](http://docs.ansible.com/)

Playbooks are yaml files. Create a yaml file, p.yaml

Yaml feels has conventions to be respected

Playbook executed via 

`ansible-playbook the-yaml-file`

You can override applicable collections via -l switch

`ansible-playbook p.yml -l server1`

### Example shell yaml

`- name: Example notice indent of 2`

`  hosts: the-applicable-hosts`

`  ansible.builtin.shell: `

`    cmd: ls`

`    chdir: /etc`


## Common gotchas

1. Indention mistakes

1. Authentication missing

1. Permission issues