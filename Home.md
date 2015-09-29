This wiki page documents the main components of the robotic platform we are developing.

# Sensors
## GPS
## Odometer
## IMU
## Occam Robotics
Create UDEV Rules for Occam-
Create a file:
/etc/udev/rules.d/occam.rules
And add this line to it:

SUBSYSTEM==”usb”, ATTRS{idVendor}==”285e”, ATTRS{idProduct}==”3efd”, MODE=”0666″

Then restart udev:

sudo service udev restart

Then unplug and re-plug the camera, and it should appear with permissions 666, allowing any user on the system to talk to the camera with libusb.

Run Occam Examples-
In the Occamx directory, run
bin/read_images_opencv

# Actuators
## Differential tank drive
Instructions on how drive Jaguar with Logitech Wireless Gamepad F710.
![](http://gaming.logitech.com/assets/47831/f710-gaming-gamepad-images.png)

**In a terminal enter the following commands:** 

$ stty -F /dev/ttyUSB0 115200

$ cd ~/catkin_ws

$ roscore

**In a new terminal enter the following commands:**

$ sudo chmod a+rw /dev/input/js0

$ rosparam set joy_node/dev "/dev/input/js0"

$ rosrun joy joy_node

**In a new terminal enter the following commands:**

$ cd ~/catkin_ws/devel/lib/jaguar

$ rosparam load ~/catkin_ws/src/jaguar/jaguar.yaml

$ ./jaguar_node

**In a new terminal enter the following commands:**

$ cd ~/catkin_ws/devel/lib/jaguar

$ ./jaguar_joystick

**Now you can control the Jaguar with the following controls via Logitech Wireless Gamepad F710:**

RIGHT-THUMBSTICK Forward - Drive Forwards

RIGHT-THUMBSTICK back - Drive Backwards

RIGHT-THUMBSTICK left - Turn Left

RIGHT-THUMBSTICK right - Turn Right

DIRECTIONAL-PAD up - Rotate Front Flippers Counter-Clockwise

DIRECTIONAL-PAD down - Rotate Front Flipper Clockwise

DIRECTIONAL-PAD right - Rotate Back Flippers Counter-Clockwise

DIRECTIONAL-PAD left - Rotate Back Flipper Clockwise

## Stewart platform

# Computing
The Jaguar is equipped with a Nvidia Jetson TK1. 

# Communication

# Power
The robot is powered by four [LiPo battery packs](http://www.hobbyking.com/hobbyking/store/__24215__Turnigy_nano_tech_5000mah_3S_65_130C_Lipo_Pack_US_Warehouse_.html) that add up to 20Ah at 22.2V.  