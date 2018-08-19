_Welcome to the drone_cnn wiki!_
# baseline
The purpose of this project is to develop a light weight convolutional neural network (CNN) that runs in real time on a Raspberry Pi 3 (RPi3) to avoid obstacles. 

The development of the neural network is done in Python using a Virtual Machine environment on Windows running Ubuntu 14.04 LTS. The appropriate CNN files are located in the _avcNet_ folder. The compiled CNN file is included in a dedicated _loiter_avoidance_ file on the companion computer RPi3 using dronekit for communication with the drone flight controller. File to be found in the _rpi3_ folder.  
# images
For training the neural network 4 categories of images are used: _fly_, _stop_, _left_, _right_. _Left_ means the drone shifts to the left to avoid the obstacle. Similar in case of _right_ images. On _stop_ the drone will land, while in case of _fly_ images the drone will continue to fly. 
# training
# testing
