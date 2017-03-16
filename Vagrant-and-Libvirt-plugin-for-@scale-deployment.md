# Introduction
* "Vagrant - the command line utility for managing the life-cycle of virtual machines." (version: 1.9.2)
* Vagrant-libvirt plugin add a provider to Vagrant which allowing Vagrant to control and provision machines via libvirt toolkit. (version 1.3.1)
* Vagrant up, destroy, suspend, resume, halt, ssh, reload, package and provision commands.

# Setup and Execution
## Vagrant and libvirt plugin setup
Here we select a VM with Ubuntu 16.04 installed as Vagrant host server.
* Vagrant installation: 

    > $ sudo apt-get install ruby-full
 
    > $ sudo apt install ruby-bundler

    > $ git clone https://github.com/mitchellh/vagrant.git

    > $ cd vagrant

    > $ bundle install

* **OR** we can install the latest version vagrant from https://www.vagrantup.com/downloads.html

    > $ wget https://releases.hashicorp.com/vagrant/1.9.2/vagrant_1.9.2_x86_64.deb 

    > $ sudo apt install ~/vagrant_1.9.2_x86_64.deb

Use below command to make sure Vagrant version as your expectation.
    > $ vagrant -version 

* Need to make sure your have all the build dependencies installed for vagrant-libvirt. 
  Ubuntu 12.04/14.04/16.04, Debian:

    > $ apt-get install qemu libvirt-bin ebtables dnsmasq

    > $ apt-get install libxslt-dev libxml2-dev libvirt-dev zlib1g-dev ruby-dev

* Need to install vagrant-libvirt use standard vagrant plugin installation method.
    > $ vagrant plugin install vagrant-libvirt



