Once you have build the Bro-Bot arm and you have followed all the steps from the Getting Started!, connect the Raspberry Pi to the OpenCr and power-up the OpenCr.

# Start the application
To run the GUI, enter the next time in your Raspberry Pi terminal:

`python /bro-bot/pi_interface/interface_pi.py`

Once run, the GUI should appear:

![Graphical user interface](https://github.com/tdumais23/bro-bot/blob/master/image_wiki/gui.PNG)

The Gui is splited in 3 sections: the manual motor control section, the manual finger control section and the routine section.

## Manual motor control

![Motor control section](https://github.com/tdumais23/bro-bot/blob/master/image_wiki/moteur_control.PNG)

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

![Finger control section](https://github.com/tdumais23/bro-bot/blob/master/image_wiki/finger_control.PNG)

With this section it's possible to chose in wich mode the fingers are controlled and send manual values to the fingers.

**Finger sliders**: Change manually the value of the fingers from the GUI from 0 to 200 when in _Control with interface mode_

**Checkbutton**: These buttons is for switching between mode. The different modes are described below:

1. **Control with interface**: The slider values from the GUI will be send over serial and control the angles of the fingers

2. **Control with glovce**: The sliders dont affect the fingers and the OpenCr will listen for the glove command instead.

3. **Lock position**: The OpenCr will stop changing the fingers values and let the fingers in their last position

4. **Torque off**: Each motor will no longer have torque so they could move freely


## Routine section

![Routine section](https://github.com/tdumais23/bro-bot/blob/master/image_wiki/routine_entry.PNG)

This section is the equivalent of a teach pendant of a industrial arm. It's possible to run individual position command or play a routine. You have the freedom to make the routines you want!

**UP**: Move the x in the routine text upward 

**DOWN**: Move the x in the routine text downward

**ADD**: Add the instruction in the litle entry below after the x in the routine text

![Add command](https://github.com/tdumais23/bro-bot/blob/master/image_wiki/add_commande.PNG)

**DELETE**: Delete the instruction with the x beside it in the routine text

**REPLACE**: Replace the instruction with the x beside it with the instruction in the little entry below the routine text

**PLAY**: Send all the instructions in the routine text from the top to the bottom. The possible instructions are listed at the end of this page

**EXECUTE**: Send the instruction with the x beside it over serial

**RECORD HAND**: Record the actual position of the fingers in a bloc in the routine text. If it's too long to receive the positions, nothing will be added.

**RECORD ARM**: Record the actual position of the joints in a bloc in the routine text. If it's too long to receive the positions, nothing will be added.


**LOOP**: If that checkbox is checked and when the play button will be pressed, the routine will run indefinitely. The loop can be stop by pressing the stop button or unchecking the loop checkbox

**STOP**: Send the stop command over serial to stop all motors from moving and ends the active routine (it will stop sending commands until play is recalled)


# Routine

## Running structure

First of all, all instrcuction is send from the top to the bottom. Only each one instruction is send at the time except when there are between parenthesis

Take a look at the next routine, the second instruction is sent after the first one is completed.
`x  moveto 1 10` 
` moveto 2 20`

In this second routine next routine, instead of only running the second instruction after the first, the whole bloc between the parenthesis is sent. Once the block finished, the last command is sent.

`x  moveto 1 10` 

` (`

` moveto 2 20`

` moveto 1 10` 

` )`

` moveto 2 0`

## Instructions

Multiple instructions can be used to control the robot:

`moveto joint_number angle_value`: Send a command to move the joint specified by the joint_number (1 to 3) with the angle value in degrees wanted. Example, move the first axis to the angle of 90 degrees :` moveto 1 90`

`finger_move finger_number finger_value`: Move the finger specified by the finger_number(1 to 3) to an angle_value (0 to 180). Example, move the first finger to angle of 180: ` finger_move 1 180`

`stop`: Stop all motors

`finger_mode mode`: Change the mode for controlling the fingers (LOCK, FREE, GUI, GLOVE). These modes are described in the section above. Exemple, control the fingers with the glove : ` finger_mode GLOVE`

`torque_control_enable`: Enable the mode in wich the robot remove all torque from a motor when it detects an excessive force on it. Can be usefull to teach the robot with it like an admitance mode.

`torque_control_disable`: Disable the functionality discussed at `torque_control_enable`

`zero joint_number`: Request the homing function of the motor specified by joint_number

`speed joint_number speed_value`: Set the speed of the specified motor to the speed_value

`rd joint_number name_of_register`: Print the register value specified by the name_of_register and by the specified motor

`wd joint_number name_of_register value`: Write in the name_of_register of the joint_number motor the value.

`Pos joint_number`: Print the actual position of the specified motor

`Move joint_number`: Print if the specified joint is moving

`Cur joint_number`: Print the actual current of the specified motor

`Torq joint_number`: Print the actual torque of the specified motor

`Vel joint_number`: Print the actual velocity of the specified motor








