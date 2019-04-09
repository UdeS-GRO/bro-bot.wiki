Once you have build the Bro-Bot arm and you have followed all the steps from the Getting Started!, connect the Raspberry Pi to the OpenCr and power-up the OpenCr.

# Start the application
To run the GUI, enter the next time in your Raspberry Pi terminal:

`python /bro-bot/pi_interface/interface_pi.py`

Once run, the GUI should appear:
**ADD IMAGE HERE**

The Gui is splited in 3 sections: the manual motor control section, the manual finger control section and the routine section.

## Manual motor control
**ADD IMAGE HERE**

With this section it's possible to control all three axis independently.

**Motor entry**: You can write any number for each joint and send these values trough serial.`

**Arrows**: These buttons increase or decrease the entry value by 10

**Close**: Close the interface

**Reset**: Set all entry values to 0

**Send**: Send all the actual entries over serial. All entries must have a value or the sent commands will be 0 for all motors

**Automatic send**: When checked, whenever you update a entry value with the arrows, that entry will be send over serial

**Homing**: Force the robot to go to its zero position

**Droplist**: Select the motor or motors to wich the Homing function will apply


## Manual finger control
**ADD IMAGE HERE**

With this section it's possible to chose in wich mode the fingers are controlled and send manual values to the fingers.

**Finger sliders**: 

**Checkbutton**: 
1. 

2.

3.

4.




