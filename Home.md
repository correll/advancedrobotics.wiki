This wiki page documents the main components of the robotic platform we are developing.

# Sensors
## GPS
## Odometer
## IMU
## Occam Robotics
Create UDEV Rules for Occam-

By default, USB devices appear as device files that are only accessible by root on the system. You need to alter udev to have it change permissions when a device is plugged in. You can also do this manually if needed.
Basically you must create a file:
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
## Stewart platform

# Computing
The Jaguar is equipped with a Nvidia Jetson TK1. 

# Communication

# Power
The robot is powered by four [LiPo battery packs](http://www.hobbyking.com/hobbyking/store/__24215__Turnigy_nano_tech_5000mah_3S_65_130C_Lipo_Pack_US_Warehouse_.html) that add up to 20Ah at 22.2V.  