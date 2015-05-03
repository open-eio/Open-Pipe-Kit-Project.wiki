# Before you get started

## Required Hardware
1. [Raspberry Pi](https://www.raspberrypi.org/) – Grab one from http://www.adafruit.com/products/2358 if you don't have one already
2. 8GB SD Card (Smaller cards may work)
3. Sensor

## 3 Setup Options
### Keyboard/mouse/monitor
1. Hardware: [keyboard, mouse, hdmi cable](http://www.adafruit.com/products/2129) + [power supply](https://www.adafruit.com/products/501) + [usb cable](http://www.adafruit.com/products/592) + [ethernet cable](http://www.adafruit.com/products/730) + monitor
2. Install OS: [instructions to setup NOOBS](https://www.raspberrypi.org/help/noobs-setup/) are the easiest way to install if you did not get a card with Raspian pre installed.

### Console Cable
1. Hardware: [console cable](http://www.adafruit.com/products/954) + [ethernet cable](http://www.adafruit.com/products/730)
2. Install OS: [Download](https://www.raspberrypi.org/downloads/) + [install](https://www.raspberrypi.org/documentation/installation/installing-images/) ([Raspian](http://www.raspbian.org/))
3. Connect: [using a console cable](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/overview)
 * I ended up using the [second link](http://changux.co/osx-installer-to-pl2303-serial-usb-on-osx-lio) to [install the driver](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/software-installation-mac) but it did not work. To fix this I found http://zittlau.ca/fix-usb-serial-console-on-raspberry-pi-for-yosemite/ You could avoid this issue by using the first link, though I think the link I found has a newer version.

### SSH
1. Hardware: [ethernet cable](http://www.adafruit.com/products/730) + [power supply](https://www.adafruit.com/products/501) + [usb cable](http://www.adafruit.com/products/592)
2. Install OS: 
3. Connect: 

## OS/software check

### Before we do anything else  
`sudo apt-get update` // This makes sure your package list is up to date.

### To check what OS is on your Pi use lsb-release  
`sudo apt-get install lsb-release` // Install  
` ` // Run

You should see  
> Distributor ID:	Debian  
> Description:	Debian GNU/Linux 7.x (wheezy)  
> Release:	7.x  
> Codename:	wheezy  

### Check your node version.  
`$ node --version` // v0.10.x is recommended if you will be interacting with USB devices 

### If node is not installed or an older version...  
```
wget http://node-arm.herokuapp.com/node_0.10.36_armhf.deb
sudo dpkg -i node_0.10.36_armhf.deb
# Check version again  
node -v
```

## OPK setup
```
mkdir drivers
 
git clone https://github.com/openpipekit/opk-temper1-cli.git
git clone https://github.com/openpipekit/opk-phant-cli.git
 
./drivers/opk-temper1-cli/install
sudo ./drivers/opk-temper1-cli/detect
 
sudo ./drivers/opk-temper1-cli/pull --path 0001:0005:01 --scale farenheit
 
sudo ./drivers/opk-temper1-cli/pull --path 0001:0005:01 --scale farenheit | ./drivers/opk-phant-cli/push --url data.sparkfun.com --public_key NJymJmGb9otlJgXpJRVz --private_key 5dyndn9mb1tE26ev2WAn --field_name temp
 
watch -n60 "sudo ./drivers/opk-temper1-cli/pull --path 0001:0005:01 --scale farenheit | ./drivers/opk-phant-cli/push --url data.sparkfun.com --public_key NJymJmGb9otlJgXpJRVz --private_key 5dyndn9mb1tE26ev2WAn --field_name temp"
```

# TIPS: 
* Use screen to keep pipe watch running without having to keep the terminal open http://aperiodic.net/screen/quick_reference 
* If you are deploying several pis you might be able to use the cheaper and lower power consumption Raspberry Pi Model A+ https://www.adafruit.com/products/2266

![](https://learn.adafruit.com/system/assets/assets/000/003/130/medium800/learn_raspberry_pi_gpio_closeup.jpg?1396791839)

## Screen
* `screen /dev/cu.usbserial 115200`
* `detach	C-a d`
* `screen -x`

http://aperiodic.net/screen/quick_reference