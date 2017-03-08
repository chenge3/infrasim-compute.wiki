# Introduction
"Vagrant - the command line utility for managing the life-cycle of virtual machines."
vagrant-vsphere - VMware vSphere provider for Vagrant, allowing Vagrant to control and provision machines using VMware 
vSphere. First, we can use vagrant to deployment InfraSIM @scale test environment on vCenter, the VMs resources allocation will follow vSphere DRS (Distributed Resource Scheduler).
We can execute vagrant up, halt, reload, provision, destroy and ssh...command on VMs in parallel.

# Setup
'''
> $ sudo apt-get install ruby-full 
> $ sudo apt install ruby-bundler
'''
Install the latest version vagrant from https://www.vagrantup.com/downloads.html
> $ wget https://releases.hashicorp.com/vagrant/1.9.2/vagrant_1.9.2_x86_64.deb 





# Reference
https://www.vagrantup.com/docs/ 
https://github.com/mitchellh/vagrant
https://pubs.vmware.com/vsphere-50/index.jsp?topic=%2Fcom.vmware.wssdk.pg.doc_50%2FPG_Ch13_Resources.15.6.html