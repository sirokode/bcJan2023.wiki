## Playbooks

Way to code ansible tasks in a permanent reproducible way

To write playbooks, consult ansible documentations at [docs.ansible.com](http://docs.ansible.com/)

Playbooks are yaml files. Create a yaml file, p.yaml

Yaml feels has conventions to be respected

Playbook executed via 

`ansible-playbook the-yaml-file`

You can override applicable collections via -l switch

`ansible-playbook p.yml -l server1`

### Formatt

The formal of the playbook is as follows ( see ansible docs for more info)

`---`

` - hosts: the hosts`

`   tasks:`

`    - name: the human readable task`

`      module:`

`        module args`


### Example shell yaml

`---1

` - hosts: the-applicable-hosts`

`   ansible.builtin.shell: `

`     cmd: ls`

`     chdir: /etc`

### Copy file

`- name: Copy file with owner and permissions`

`  copy:`

`    src: /srv/myfiles/foo.conf`

`    dest: /etc/foo.conf`

`    owner: foo`

`    group: foo`

`    mode: '0644'`

That should fail.

That should fail, but with become, should pass

NB: become is for remote, not local(@controller). If need read privileges on src file, have task that grants read to others first ( o+r)

### Copy part 2

`- name: Copy file with owner and permissions`

`  become: yes`

If source requires read permission, have task to do that first : o+r first

### Tasks
You can group multiple tasks under tasks

`- name: Copy file with reader allow reads permissions`

`  tasks:`

`   - hosts: localhost`

`      become: true`

`      name: provide o+r privileges for source`

`        - file:`

`          path: /home/ubuntu/foo.conf`

`          mode: o+r`

`  
`    - hosts: test`

`      become: yes`

`      copy:`

`        src: /home/ubuntu/foo.conf`

`        dest: /etc/foo.conf`

`        owner: foo`

`        group: foo`

`        mode: '0644'`


## Common gotchas

1. Indention mistakes

1. Authentication missing

1. Permission issues

## Other stuff

See docs.ansible.com for more details or just google

Examples:

* Add debug info with register: thingy and -debug: thingy, see example in github
* Multiple shell commands separated via |, see github example

