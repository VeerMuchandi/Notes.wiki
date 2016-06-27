# Using RHEL 7.1 Vagrant Image on MAC


Download RHEL 7.1 Vagrant box for VirtualBox from https://access.redhat.com/downloads/content/293/ver=1/rhel---7/1.0.1/x86_64/product-software
The box will be downloaded as rhel-server-virtualbox-7.1-3.x86_64.box


Assuming vagrant is already installed on the MAC in a folder vagrant, 

> $ cd vagrant

>$ mkdir rhel7.1

>$ mv ~/Downloads/rhel-server-virtualbox-7.1-3.x86_64.box .

>$ vagrant init

>$ vi Vagrantfile

>$ vagrant up
register the box with RedHat credentials

>$ vagrant ssh-config | grep IdentityFile | awk '{print $2}'| sed "s/\"//g"

>$ ssh-add /Users/<UserName>/vagrant/rhel7.1/.vagrant/machines/default/virtualbox/private_key

>$ brew install ssh-copy-id

>$ ssh-copy-id vagrant@192.168.34.10

>$ ssh vagrant@192.168.34.10