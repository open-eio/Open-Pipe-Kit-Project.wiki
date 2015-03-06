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

### If node is not installed or an older version...  
`wget http://node-arm.herokuapp.com/node_latest_armhf.deb` // Download latest  
`sudo dpkg -i node_latest_armhf.deb` // Install  
`node -v` // Check version again  
source: http://weworkweplay.com/play/raspberry-pi-nodejs/

### Install thingpipe  
`npm install -g thingpipe` // You may get a bunch of "npm WARN unmet dependency" messages but you can most likely ignore them  
`pipe --version` // Check that pipe is working

### How to use the pipe command  
https://github.com/open-eio/Open-Pipe-Kit/issues/3#issue-53931785

TIP: Use screen to keep pipe watch running without having to keep the terminal open http://aperiodic.net/screen/quick_reference