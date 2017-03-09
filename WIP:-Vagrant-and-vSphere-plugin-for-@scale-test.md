# Introduction
"Vagrant - the command line utility for managing the life-cycle of virtual machines."
vagrant-vsphere - VMware vSphere provider for Vagrant, allowing Vagrant to control and provision machines using VMware 
vSphere. First, we can use vagrant to deployment InfraSIM @scale test environment on vCenter, the VMs resources allocation will follow vSphere DRS (Distributed Resource Scheduler).
We can execute vagrant up, halt, reload, provision, destroy and ssh...command on VMs in parallel.

## Vagrant and vSphere plugin setup
Here we select a VM with Ubuntu 16.04 installed as Vagrant host server.

Vagrant installation:

> $ sudo apt-get install ruby-full
 
> $ sudo apt install ruby-bundler

> $ git clone https://github.com/mitchellh/vagrant.git

> $ cd vagrant

> $ bundle install

**OR** we can install the latest version vagrant from https://www.vagrantup.com/downloads.html

> $ wget https://releases.hashicorp.com/vagrant/1.9.2/vagrant_1.9.2_x86_64.deb 

> $ sudo apt install ~/vagrant_1.9.2_x86_64.deb

After the installation execute "vagrant -v" to make sure Vagrant version as your expectation.

Install vagrant-vsphere plugin:

> $ vagrant plugin install vagrant-vsphere

## The vagrant-vsphere box are hosted via Atlas in "InfraSIM/infrasim-compute" organization, we can define it in Vagrantfile.
   https://atlas.hashicorp.com/InfraSIM/boxes/infrasim-compute

## Prepare for the Vagrantfile base on test vCenter environment, an example is uploaded to GitHub InfraSIM/tools/@scale repo for reference.
   https://github.com/InfraSIM/tools
   
   






# Reference
https://www.vagrantup.com/docs/ 
https://github.com/mitchellh/vagrant
https://pubs.vmware.com/vsphere-50/index.jsp?topic=%2Fcom.vmware.wssdk.pg.doc_50%2FPG_Ch13_Resources.15.6.html