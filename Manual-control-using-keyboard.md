## Keyboard Control Usage Instruction
Before usage, please go through the [setup instruction](#setup-instruction).

To control a particular drone (e.g. jurong), add the following line to the [section](https://github.com/ntu-aris/caric_mission/blob/2f0f072442f9e8f6dd3aa4ead5f662586b832798/launch/run_mbs.launch#LL90C45-L90C45) of the launch file (e.g. [run_mbs.launch](https://github.com/ntu-aris/caric_mission/blob/master/launch/run_mbs.launch)) that spawns the drone:
```xml
   <arg name="manual_control"    value="false" />
```
After adding the line, the section becomes something like this:
```xml
    <include file="$(find caric_mission)/launch/spawn_uav.launch">
        <arg name="manual_control"    value="true" />
        <arg name="mav_name"          value="firefly" />
        <arg name="namespace"         value="jurong" />
        ...
        ...
    </include>
```
Then, launch the simulation using
```bash
roslaunch caric_mission run_mbs.launch
```
A keyboard GUI showing green bars should pop up, indicating the current keyboard inputs. To control the drone, you have to keep the keyboard GUI active, and follow the key mapping below:
```
W:     MOVE up (positive vertical velocity)
S:     MOVE down (negative vertical velocity)
A:     YAW left
D:     YAW right
UP:    PITCH forward (positive velocity in body x-axis)
DOWN:  PITCH backward (negative velocity in body x-axis)
LEFT:  ROLL left (positive velocity in body y-axis)
RIGHT: ROLL right (negative velocity in body y-axis)
Y:     CAMERA PITCH up
H:     CAMERA PITCH down
G:     CAMERA YAW left
J:     CAMERA YAW right
```
Note that you will have to keep pressing and releasing the key for command generation. Have a try!

## Setup Instruction
Acknowledgement: this instruction is adapted from [RotorS wiki](https://github.com/ethz-asl/rotors_simulator/wiki/Setup-virtual-keyboard-joystick) with slight modifications.

### Install Python-uinput

Note: the source repository is only needed temporarily so it can be cloned anywhere

    git clone https://github.com/devbharat/python-uinput
    cd python-uinput
    python setup.py build
    sudo python setup.py install

You must have the uinput kernel module loaded to use Python-uinput. To load the module, run:

    modprobe -i uinput

### Configure device permissions

Next, we need to allow programs access to the uinput device:

    cd udev-rules
    sudo cp 40-uinput.rules /etc/udev/rules.d

You might have to restart the machine for the new permissions to take effect.

If this alone does not solve the permissions issue you might have to add your user account to the uinput group:

    sudo addgroup uinput
    sudo adduser $USER uinput

Once again, restart the machine for the new permissions to take effect.

To test if everything is working properly, run the command below and verify that the virtual keyboard joystick GUI is running, with bars for throttle/roll/pitch/yaw, and responds to keyboard strokes when active:

    rosrun rotors_joy_interface key_joystick.py

Once everything is working properly, the cloned Python-uinput repo can be removed.

### Install ROS joystick package

Depending on your ROS configuration, you might have to install the joystick package:

    sudo apt-get install ros-$ROS_DISTRO-joy
