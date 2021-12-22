_Welcome to the drone_cnn Wiki!_

# baseline
The purpose of this project is to develop a light-weight convolutional neural network (CNN) that runs in real time on a Raspberry Pi 3 (RPi3) to avoid obstacles. Additionally a ROS paragraph is included for ArduCopter SITL-CNN simulation.

This Wiki describes three CNN approaches: a first approach describing the development of a small cnn, a second approach using the donkeycar environment, and a third approach using transfer learning by means of a jupyter notebook.

### Prerequisites: 
CNN: 
Python (version>3.5), Keras + Tensorflow, Opencv 4.1, Dronekit, Ardupilot-PX4, Pi-cam, Donkeycar, Google Colab

SITL:
Python (version>2.7, version>3.5 provided rospkg and catkin_pkg installed for python3), ROS Melodic, Gazebo 9, Ardupilot Gazebo plugin, and ROS web_video_server package. In case of python3 create a new_catkin_ws with catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3 -DPYTHON_INCLUDE_DIR=/usr/include/python3.6m -DPYTHON_LIBRARY=/usr/lib/x86_64-linux-gnu/libpython3.6m.so.

# first cnn approach
The development of the neural network is done in Python using either Ubuntu 18.04 LTS, or Windows 10. The appropriate CNN files are located in the _avcNet_ folder. The compiled CNN file is included in a dedicated _loiter_avoidance_ file on the drone companion computer RPi3. Dronekit is used to communicate with the drone flight controller. Files to be found in the _rpi3_ folder. 

 
### images
For training the neural network 4 categories of images are used: _fly_, _stop_, _left_, _right_. _Left_ means the drone shifts to the left to avoid the obstacle. Similar in case of _right_ images. On _stop_ the drone will land, while in case of _fly_ images the drone will continue to fly.

The images are collected from video streams using the _VLC_ media player. In the _VLC Tools_ tab, choose _preferences_ and check _show settings all_. Go to _video_, select _Filters_ and check _Scene video filter_. Properties of the _Scene filter_ can be set by scrolling down at the _Filters_ tab and select _Scene filter_. Playing a video will result in sequences of captured images. 

To resize/convert the captured images, _FastStone_ image viewer is used. Select the _extra_ tab and convert selected images (F3). The resized images are copied to the different sub folders _fly_, _stop_, _left_ and _right_ at _imag1_ folder

### training
To train the neural network, open a terminal and run _train_avcnet_2.py_ with the appropriate arguments (`python train_avcnet_2.py -d ./imag_1 -m avcnet_v8.model -p ./avcnet_v8.png`). _train_avcnet_tf.py_ has to be chosen if the tensorflow.keras (tf.keras module) is used for training. A number of files will be generated: a model file, avcnet_v8.model; a graphic file, avcnet_v8.png, showing the learning/error curves and a best model file, avcnet_best_8.hdf5.

The avcnet_best_8.hdf5-file can be converted to a tensorflow tf_model_cv.pb-file using the python k2tf.py script. This pb-file can be used with the DNN module of OpenCV for inference, either with Intel's neural computing stick either using OpenCV's backend (see loiter_avoid.py).

### testing
To test the trained neural network run:
* `python avc_video_1.py -v ./IA_video.avi` for testing streaming video
* `test_avcnet_1.py -m ./avcnet_best_8.hdf5 -i ./examp/mccb_5.jpg -s ./pics/mccb_5.jpg` in case of images

The test video, IA_video.avi at _avcNet_, is made using _VSDC free video editor_.
To run the CNN application on RPi3, install dronekit, Keras + tensorflow, opencv 4.1 on RPi3 and copy the file loiter_avoid.py + avcnet_best_8.hdf5 and tf-model_cv.pb. 

# second cnn approach
In order to use the donkeycar environment for our ardupilot application, a number of files have to be replaced/added in the original donkeycar installation ([installation docs donkeycar](http://docs.donkeycar.com/)). The added/replaced files can be found in the folder _donkeycar_. The advantage of using donkeycar is its integrated environment. 

### images
The pc (windows or linux) installed version of donkeycar is used for training purposes. The RPi3 version on the drone companion computer operates in 2 modes: rover (similar to the original donkeycar) or copter. Modes to be selected in the _ardupilot.py_ file by setting _arducopter = TRUE_ in case of copter mode or _FALSE_ if rover mode is desired. In this Wiki the focus is on the copter mode. This copter mode is primarily used for capturing images. Remark that one has also to select _ARDUPILOT = TRUE_ in _myconfig.py_. Flying the copter and using a 3-way switch (_fly, avoid, stop_) combined with the roll stick on the radio, yield captured images labeled: _fly, left, right and stop_ similar to the first approach. This is achieved by only using the _steering label_ in the _record.json_ files with values -0.9 in case of _fly_, -0.3 in case of _left_, 0.3 in case of _right_ and 0.9 in case of _stop_ (the _throttle label_ is not used). The captured images are found in the _donkeycar-mycar data_ folder on the RPi3 using the appropriate _tub format_ of donkeycar. Once capturing is finished the data has to be transferred to the pc for training. 

One can also add photos in the appropriate _tub format_ from sorted photos of approach 1, by running _phot2tub.py_. The captured images can be visualized/edited using _tubclean_ (see donkeycar docs), shown in figure 1.

One has also the option to select _ROSCAM_ in _myconfig.py_. In this way a ardupilot-sitl-gazebo environment is integrated in _Donkeycar_. Requirements: installation of ros _web_video_server_ package and _copter_ros.py_ in the _parts_ folder of Donkeycar. This ardupilot-sitl-gazebo integration enables to collect images in the gazebo_iris_world as described above. Further details to be found in the paragraph on ROS-GAZEBO cnn SITL.

![figure 1: tubclean visualization](https://github.com/avncalst/drone_cnn/blob/master/images/tubclean.png)
*Fig. 1: tubclean visualization*


### training
In order to train the categorical cnn the _default_avcnetCV_ model, similar to the model of approach 1, is added to the _keras.py_ file. In the pc _myconfig.py_ select _DEFAULT_MODEL_TYPE = 'copter'_, _IMAGE_W = 64, IMAGE_H = 64_ and _BATCH_SIZE = 64_ and run the training command: 

`python manage.py train --model=./mycar/models/avcnet.h5 --aug`.
 
Using the k2tf.py script one can convert the h5-file to a pb-file.

### testing
See approach 1. It has to be remarked that the _default_avcnetCV_ model performs better than the embedded categorical model of donkeycar. Probably due to more parameters to train.

**remark**:
If one uses the donkeycar environment, the captured RGB images are converted to BGR images during training. This has to be taken into account during the inference phase, because the cnn network is trained with BGR images.
 
# third cnn approach
This third approach relies on transfer learning and is described in the jupyter notebook _quantClass.ipynb_. The classification model uses the MobileNet V2 feature extractor and a customized classification head. The training is done using Google's Colab. It produces a quantized model suitable for tensorlite inferencing on a usb accelerator. More details can be found in the _transfer_learning_ folder.

# obstacle avoidance
A python script for obstacle avoidance, _loiter_avoid.py_, is included in folder rpi3. The script uses multi-threading. Thread1 takes care of AI image processing yielding fly or avoid states depending on the calculated _fly probabilities_ compared to thresholds _Vt1_ and _Vt2_. The basic avoidance algorithm is shown in figure 2.

![figure 2: basic avoidance algorithm](https://github.com/avncalst/drone_cnn/blob/master/images/thread1.png)

*Fig. 2: basic avoidance algorithm*

The sliding of the drone to left, right or landing is handled by thread2. The communication between thread1 and thread2 is done by _Events_. A brief flowchart of thread 2 is shown in figure 3.

![figure 3: drone sliding](https://github.com/avncalst/drone_cnn/blob/master/images/thread2.png)

*Fig. 3: drone sliding*

# ROS-GAZEBO cnn SITL
### added/modified files
A _gimbal_ros_cam_ folder (comprising a _meshes_ folder, a _model.config_ and a _model.sdf_ file) is added to replace the Gazebo ArduPilot plugin built-in camera with a _ros_cam_ camera. Next the modified folder _models_ contains the _iris_with_ardupilot_ and _iris_with_standoffs_ folders. _pilot_ is a ROS custom subscriber package, containing several folders and files. F.i. the _launch_ folder contains the _iris_world.launch_ file, launched by the _ros_iris.sh_ script. The _iris_world.launch_ file starts a _web_video_server_ node or a rospy subscriber node by out-commenting the nodes. The _autopilot.py_ rospy subscriber script is located in the _src_ folder. The callback function of the python script reads the copter camera images and runs the artificial intelligence avoiding script, similar to the one described above. In the _worlds_ folder one has the customized _iris_arducopter_runway.world_: blue sky, runway deleted and a walking human added.

### ArduPilot SITL
First launch SITL with a simple shebang script, located in the _ArduCopter_ folder:

`#!/usr/bin/env bash`

`../Tools/autotest/sim_vehicle.py -f gazebo-iris --console -L MCCB --map --out 192.168.1.13:15440`

Using the _--out_ option enables the connection of f.i. a windows pc with Mission Planner. Enable a joystick module if one wants to control the drone with a Taranis radio.

### ArduPilot ROS-GAZEBO

Secondly ROS-GAZEBO is launched  by the shebang script located in the _src_ folder of the _pilot_ package:

`bash ros_iris.sh`

Next one can start the donkeycar environment for sitl image collection as described above.

In figure 4 a ROS-GAZEBO Ardupilot image is shown. 


![figure 4: gazebo](https://github.com/avncalst/drone_cnn/blob/master/images/default_gzclient_camera.jpg)

*Fig. 4: gazebo image*

# links

* [artificial intelligence for object avoidance - YouTube](https://www.youtube.com/watch?v=9Z6IwYKWYtY&feature=youtu.be)
* [artificial intelligence for object avoidance - DIY blog](https://diydrones.com/profiles/blogs/obstacle-avoidance-using-a-convolution-neural-network) 
* [CNN for obstacle avoidance - YouTube](https://www.youtube.com/watch?v=LY7nqEQ_kP0&feature=youtu.be)
* [CNN for obstacle avoidance - DIY blog](https://diydrones.com/profiles/blogs/convolutional-neural-network-2-for-advoiding-obstacles)
* [cnn for drone object avoidance - YouTube](https://www.youtube.com/watch?v=4cZXD8kSYtw)
* [improved inference speed on rpi3 using Intel's NCS1 - DIY blog](https://diydrones.com/profiles/blogs/improved-inference-speed-on-rpi3-using-intel-s-ncs1)
* [ardupilot-rover compatible to an autonomous donkeycar - DIY blog](https://diydrones.com/profiles/blogs/adaptation-of-a-ardupilot-rover-to-an-autonomous-donkeycar)
* [ardupilot-sitl - DIY blog](https://diydrones.com/profiles/blogs/arducopter-sitl-for-artificial-intelligence)
* [DJI TELLO face tracking - YouTube](https://www.youtube.com/watch?v=x0kjJuWiibs)
* [DJI TELLO face tracking - DIY blog](https://diydrones.com/profiles/blogs/dji-tello-becomes-smart)
* [AI Python script controls DJI drone](https://www.youtube.com/watch?v=fEGiTKeYNMw)
* [Quadcopter with OAK-D depthAI](https://www.youtube.com/watch?v=pEtNWOf0yoo)


# references
* The CNN part of the code is inspired on the work of Adrian Rosebrock at [PyImageSearch](https://www.pyimagesearch.com/author/adrian/)
* [Ardupilot](https://ardupilot.org/)
* [Donkeycar](https://www.donkeycar.com/)
* [ROS](https://www.ros.org/)
* [GAZEBO](http://gazebosim.org/)
* ROS tutorials from [tiziano fiorenzani](https://github.com/tizianofiorenzani/ros_tutorials)
