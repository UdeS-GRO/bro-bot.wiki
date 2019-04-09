# Getting started
The sections below will explained how to setup your computer and your Raspebery Pi to use and program properly the robot.

# Software 

## IDE for the OpenCr
The robotis web site has a very good step-by-step documentation of how to configure yout Arduino IDE to program the OpenCr. 
We have follow this procedure for our Windows computers but it didn't work very well for the Raspbian operating system of the raspberry Pi. 
Because of this detail, we program only the OpenCr board with our Windows computer.

Link to the step-by-step procedure (section 4) :http://emanual.robotis.com/docs/en/parts/controller/opencr10/

## Configure the Pi to communicate from Serial Port

You must begin by enabling the serial protocol on your Raspberry Pi, you can find the steps on this link below : 

https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/enabling-serial-console

## Create a rule to always correctly find the openCr

Once your Raspberry Pi is ready, you want to make sure you always find the OpenCR when you communicate with it. For the moment, it is usually in dev/ttyACMx where x is a number. Because x can change, if you just write serial.Serial("/dev/ttyACM0") in your code, you can't be sure it will refer to your OpenCR. You could write a code that try every number and find it, but if there is more than one device connect it could be complicated.  

 **SO**, did you know you can write rules that your Pi will always follow? By instance, you could write a rule that recognize your OpenCR and always link it to the same name. 

Here is how to write this rule:
- Open your terminal
- look for the id of the openCr with the command: lsusb. Usually it should be 0483 5740
- enter command : sudo nano /etc/udev/rules.d/98-myOpenCR.rules
- write:  SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", SYMLINK+="myOpenCR"

_you can't copy/paste it. Just retype this_  
![Text in nano to create a symlink with udev rules](https://github.com/tdumais23/bro-bot/blob/master/UdevWiki.JPG)
- CTRL + X to exit, CTRL + Y to save and enter
- then restart udev in the terminal with : sudo /etc/init.d/udev restart
- check yourself by going in the folder "rules.d" with the path: /etc/udev/rules.d. You should see your rule.

![check the udev rule 98-myOpenCR.rules](https://github.com/tdumais23/bro-bot/blob/master/finalUdevPicture.PNG)
- FINALLY, in your python code, use serial.Serial("/dev/myOpenCR",115200)

If everything look good, but it still doesn't work, just restart your Pi and it should be alright.

In summary, we wrote a rule that looks for the 2 attribute idVendor and idProduct and link the device with this ID to myOpenCR. We use nano to write the text because we find it simple, but you could use an other text editor like vim. Also, sudo means "superUser do" because you need to be the administrator to create these rules. Hence, it may be looking for your password the first time you use it.

Two links that help us to do this:

https://askubuntu.com/questions/783357/create-a-symlink-in-dev-using-etc-udev-rules 
https://unix.stackexchange.com/questions/81754/how-to-match-a-ttyusbx-device-to-a-usb-serial-device/81940

## Install Fritzing
Fritzing is a easy-to-use software to design PCB board and have a nice graphical circuit designer. A lot of Arduino projects use that sofware to design electrical circuits. 

Some circuits in this project are drawn in Fritzing so you will need to install it to read those files.

To install it:
1. Download the software for your computer operating system at that [link](http://fritzing.org/download/).

2. Follow the installation wizard


## Import the Bro-bot repository
On your Raspberry Pi terminal, go to your home directory:
`cd `

Import the repository
`git clone https://github.com/tdumais23/bro-bot.git`