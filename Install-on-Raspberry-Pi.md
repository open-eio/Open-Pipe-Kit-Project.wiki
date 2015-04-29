## Before you get started
1. [Raspberry Pi](https://www.raspberrypi.org/) – Grab one from http://www.adafruit.com/products/2358 if you don't have one already
2. 8GB SD Card – You can get one [here](http://www.adafruit.com/products/1583) with the "NOOBS" installer on it.
3. [Raspbian](http://www.raspbian.org/) – These [instructions to setup NOOBS](https://www.raspberrypi.org/help/noobs-setup/) are the easiest way to install if you did not get a card with Raspian pre installed.
4. You also need a  and either...
 * A [keyboard, mouse, hdmi cable](http://www.adafruit.com/products/2129) + [power supply](https://www.adafruit.com/products/501) + [ethernet cable](http://www.adafruit.com/products/730) + monitor
 * A [console cable](http://www.adafruit.com/products/954) + [ethernet cable](http://www.adafruit.com/products/730)
 * An [ethernet cable](http://www.adafruit.com/products/730) + [power supply](https://www.adafruit.com/products/501)

### Getting into the pi

The first thing you need to do is to access the command line on the Pi. Here are links to instructions for your 3 different options:
* [Console cable](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/overview)
 * I ended up using the [second link](http://changux.co/osx-installer-to-pl2303-serial-usb-on-osx-lio) to [install the driver](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/software-installation-mac) but it did not work. To fix this I found http://zittlau.ca/fix-usb-serial-console-on-raspberry-pi-for-yosemite/ You could avoid this issue by using the first link, though I think the link I found has a newer version.
* [Ethernet]()
* [Keyboard/mouse/monitor]()

### OS/software check

#### Before we do anything else  
`sudo apt-get update` // This makes sure your package list is up to date.

#### To check what OS is on your Pi use lsb-release  
`sudo apt-get install lsb-release` // Install  
` ` // Run

You should see  
> Distributor ID:	Debian  
> Description:	Debian GNU/Linux 7.x (wheezy)  
> Release:	7.x  
> Codename:	wheezy  

#### Check your node version.  
`$ node --version` // v0.10.x is recommended if you will be interacting with USB devices 

#### If node is not installed or an older version...  
```
wget http://node-arm.herokuapp.com/node_0.10.36_armhf.deb
sudo dpkg -i node_0.10.36_armhf.deb
# Check version again  
node -v
```

### Install opk-pipe-cli  
```
# You may get a bunch of "npm WARN unmet dependency" messages but you can most likely ignore them  
sudo npm install -g opk-pipe-cli 
# Check that pipe is working
pipe --version 
```

### How to use the pipe command  
https://github.com/open-eio/Open-Pipe-Kit/issues/3#issue-53931785

TIP: 
* Use screen to keep pipe watch running without having to keep the terminal open http://aperiodic.net/screen/quick_reference 
* If you are deploying several pis you might be able to use the cheaper and lower power consumption Raspberry Pi Model A+ https://www.adafruit.com/products/2266