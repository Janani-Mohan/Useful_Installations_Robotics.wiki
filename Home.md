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







