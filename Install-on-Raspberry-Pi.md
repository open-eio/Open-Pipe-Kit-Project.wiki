

### Getting started  
This guide assumes you are running [Raspbian](http://www.raspbian.org/) (Debian 7 – Wheezy) which can be downloaded from http://www.raspberrypi.org/downloads/

Before we do anything else  
`sudo apt-get update` // This makes sure your pack list is up to date.

### To check what OS is on your Pi use lsb-release  
`sudo apt-get install lsb-release` // Install  
`lsb_release -a` // Run

You should see  
> Distributor ID:	Debian  
> Description:	Debian GNU/Linux 7.0 (wheezy)  
> Release:	7.0  
> Codename:	wheezy  

### Check your node version.  
`$ node --version` // v0.12.0 seems to work

### If node is not installed...  
https://github.com/joyent/node/wiki/installing-node.js-via-package-manager

### If you have an older version of node...  
  