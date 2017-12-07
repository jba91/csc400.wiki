The HoneyPot is a vanilla CentOS7 installation installed on a Digital Ocean Droplet.
## Updated the Operating System
Use yum to apply all patches to CentOS:

`# yum update`

## Create User Account

Use the Linux command useradd to create my user account and home directory

`# useradd -d /home/jba -c "Jonathan Aliwalas" -m jba`

`# grep wheel /etc/group
wheel:x:10:centos,jba`

and uncomment the following in /etc/sudoers(edit via /sbin/visudo)

`wheel ALL=(ALL)   ALL`

## Installed my ssh public key 
`$ mkdir /home/jba/.ssh`
`touch /home/jba/.ssh/authorized_keys`

## Lockdown access in /home/jba/.ssh/authorized_keys

`$ chmod 700 /home/jba/.ssh/`

`$ chmod 600 /home/jba/.ssh/authorized_keys`

## Disable root login and password authentication
In /etc/sshd/sshd_config:

`PermitRootLogin no
 PasswordAuthentication no`

## Change default ssh port
For some security by obscurity I changed the default ssh TCP port:In /etc/ssh/sshd_config, we changed `Port 22` to `Port 45678`

## Configure ssh for each user
Since we only allow ssh key authentication, we installed our ssh public keys on the honeypot. Public keys are installed in ~./ssh/authorized_keys

`$ cat /home/jba/.ssh/authorized_keys`

`ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCXlYljY4eKMqh2hFGzHFXhYmPAMq8YAy31tX29MIg9+YlqYZRT04oAoklSTiCZ855PRkBa3i9JqtL/nQbwazxpjnjJm+dVd+5eLsToqkGxT4MJKIvZ+i9e+Al4mSbDEjRC8ewSOiFjdwncbOEuv6EdEB5KJrrptqnd9LfJc++j+DCPEFSeWlFIo7mDrxT9rCVobFH8zgs/GULS3x0dtdwSV7NM27zggCw63j7hYvyT1ID21hhIvh4qb/wyZXSiw0b7TWDewZU43ZdSTp+cQBvvJ9NdcQnRqiDk1QHaajb0XH7XzIVKCgkGsXfYVc0wERLtp/Vwr2QCwwJOwA+jooZ7 jba@Frosty`

Note the permissions on the directory and ssh files:
`$ ls -ld /home/jba/.ssh/
drwx------ 2 jba jba 29 Oct  1 15:48 /home/jba/.ssh/`

`$ ls -ld /home/jba/.ssh/authorized_keys 
-rw------- 1 jba jba 392 Oct  1 15:48 /home/jba/.ssh/authorized_keys`

Note that both files are owned by jba and cannot be read or modified by anyone else. The same process was repeated for user jba. To enable the changes I made to sshd, we need to restart sshd:

`$ sudo systemctl restart sshd`

## Installed Python3
I did this on the Honeypot and for the clients
`$ sudo yum -y groupinstall development`

`$ sudo yum -y install https://centos7.iuscommunity.org/ius-release.rpm`

`$ sudo yum -y install python36u`

`$ sudo yum -y install python36u-pip`

`$ sudo yum -y install python36u-devel`

Next: [Firewalld Configuration](https://github.com/jba91/csc400/wiki/Configure-Firewalld)