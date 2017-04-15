Welcome to the Useful_Installations_Robotics wiki!

# OpenRave Installation 

## You need to install the following programs:

    sudo apt-get install cmake g++ git ipython octave python-dev python-h5py python-numpy python-pip python-scipy python-sympy qt4-dev-tools zlib-bin

## You need to install the following dependencies:

    sudo apt-get install libsoqt4-dev libsoqt-dev-common libopenscenegraph-dev liblapack-dev libpcre++-dev libode-dev libbullet-dev libboost-all-dev libxml2-dev collada-dom2.4-dp*

## Build it with CMake:

    cd openrave
    mkdir build
    cd build
    cmake ..
    make
    sudo make install

## Test your installation:

    openrave.py --example simplemanipulation


# ROS Installation 

## STEP 1 : Configuration

Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse" in Software sources.

## STEP 2 : Setup your sources.list 

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

## STEP 3 : Set up your keys

    sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

## STEP 4: Installation

    sudo apt-get update
    sudo apt-get install ros-indigo-desktop-full

## STEP 5: Initialize rosdep

    sudo rosdep init
    rosdep update

## STEP 6: Environment setup

    echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
    source ~/.bashrc


# KINECT Installation 

## Download libfreenect2 source 

    git clone https://github.com/OpenKinect/libfreenect2.git
    cd libfreenect2

## Download upgrade deb files 

    cd depends; ./download_debs_trusty.sh

## Install build tools 

    sudo apt-get install build-essential cmake pkg-config

## Install libusb

    sudo dpkg -i debs/libusb*deb

## Install TurboJPEG 

    sudo apt-get install libturbojpeg libjpeg-turbo8-dev

## Install OpenGL (Ubuntu Trusty)

    sudo dpkg -i debs/libglfw3*deb; sudo apt-get install -f; sudo apt-get install libgl1-mesa-dri-lts-trusty

## Install OpenCL (Intel, Ubuntu 14.0.4)

    sudo apt-add-repository ppa:floe/beignet; sudo apt-get update; sudo apt-get install beignet-dev; sudo dpkg -i debs/ocl-icd*deb

## Build 

    cd ..
    mkdir build && cd build
    cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/freenect2
    make
    make install

## Set up udev rules for device access: 

    sudo cp ../platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/, then replug the Kinect

## Run the test program: 
   
    ./bin/Protonect

## Create a catkin workspace
    mkdir -p ~/catkin_ws/src && cd ~/catkin_ws/src
    git clone https://github.com/code-iai/iai_kinect2.git
    cd iai_kinect2
    rosdep install -r --from-paths .
    cd ~/catkin_ws
    catkin_make -DCMAKE_BUILD_TYPE="Release"

## Connect your sensor and run `kinect2_bridge`

    roslaunch kinect2_bridge kinect2_bridge.launch

## View your frames

    rosrun kinect2_viewer kinect2_viewer 






