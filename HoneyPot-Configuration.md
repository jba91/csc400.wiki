The HoneyPot is a vanilla CentOS7 installation installed on a Digital Ocean Droplet.
## Updated the Operating System
Use yum to apply all patches to CentOS:

`yum update`

## Create User Account

Use the Linux command useradd to create my user account and home directory

`useradd -d /home/jba -c "Jonathan Aliwalas" -m jba`


## Installed my ssh public key in /home/jba/.ssh/authorized_keys
`chmod 600 /home/jba/.ssh/authorized_keys`

## Lockdown access

##  Disable root login in sshd