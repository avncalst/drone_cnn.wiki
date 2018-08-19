_Welcome to the drone_cnn wiki!_
# baseline
The purpose of this project is to develop a light weight convolutional neural network (CNN) that runs in real time on a Raspberry Pi 3 (RPi3) to avoid obstacles. 

The development of the neural network is done in Python using a Virtual Machine environment on Windows running Ubuntu 14.04 LTS. The appropriate CNN files are located in the _avcNet_ folder. The compiled CNN file is included in a dedicated _loiter_avoidance_ file on the companion computer RPi3 using dronekit for communication with the drone flight controller. File to be found in the _rpi3_ folder. 

Prerequisites: Python 2.7, Keras + Tensorflow, Opencv 3.3, Dronekit, Ardupilot-PX4 
# images
For training the neural network 4 categories of images are used: _fly_, _stop_, _left_, _right_. _Left_ means the drone shifts to the left to avoid the obstacle. Similar in case of _right_ images. On _stop_ the drone will land, while in case of _fly_ images the drone will continue to fly.

The images are collected from video streams using _VLC_ media player. In the _Tools_ tab, choose _preferences_ and check _show settings all_. Go to _video_, select _Filters_ and check _Scene video filter_. Properties of the _Scene filter_ can be set by scrolling down at the _Filters_ tab and select _Scene filter_.

To resize/convert the captured images FastStone image viewer is used. Select the extra tab and convert selected images (F3).
# training
# testing
