Welcome to the Useful_Installations_Robotics wiki!

# OpenRave Installation 

## You need to install the following programs:

    sudo apt-get install cmake g++ git ipython octave python-dev python-h5py python-numpy python-pip python-scipy python-sympy qt4-dev-tools zlib-bin

## You need to install the following dependencies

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


