# Virtual machines setup
Addresses within 192.168.180.0/24\
Hostname: (Centos) `hostnamectl set-hostname <new name>`\
Default virtual switch to communicate with the internet on eth0\
Additional internal switch with static IPs on eth1:
> * (CentOS)\
> `vim /etc/sysconfig/network-scripts/ifcfg-eth1`\
> `DEVICE=eth1`\
> `BOOTPROTO=none`\
> `ONBOOT=yes`\
> `PREFIX=24`\
> `IPADDR=169.254.1.100 (169.254.0.0/16?)`\
> `systemctl restart network`

# Ansible installation
installation from standard package system depending on the Linux distribution. Here CentOS, hence rpms.

# Ansible configuration
* inventory
Hosts configured in /etc/ansible/hosts (just a standard inventory - to change it one has to change inventory value in ansible.cfg, hosts is the default)\
`ansible --list-hosts all`\
It is recommended to include also an ansible controller into the inventory in order to manage itself. To simplify that one should add an ansible_connection spec like:\
`[control]`\
`ansible-controller ansible_connection=local`

# Ansible control
## Targets
One of elementary elements of the command is target specification like
`ansible -m ping all`, where all is a target specification.\
There is plenty of possibilities:
* `all` - all hosts from the repository
* `*` - wildcards as usual
* section names like `control`
* several sections connected by colon like `webservers:control`

## Modes
* `ansible -m ping <target>`
* `ansible -m command -a '<command spec e.g. hostname>' <target>`

# Playbooks
Example:
<pre>
---
  - hosts: all
    tasks:
      - name: a custom command
        command: hostname

      - name: deploy to control
        git: 
          repo:git@github.com:mylogin/hello.git
          dest: /home/mylogin/hello

      - name: a transfer
        copy: src=/home/mylogin/hello dest=/home/svc/hello
        notify: action to be performed after something

    handlers:
      - name: action to be performed after something
        command: ls -l
</pre>      

