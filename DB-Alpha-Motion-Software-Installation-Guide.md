This guide assumes that you are running Ubuntu 18.

# 1) SET USB LATENCY
Start by setting the USB latency for fast communication. When connected to DB-Alpha, this can be done by running the following command:

    sudo usermod -aG dialout $USER && echo 1 | sudo tee /sys/bus/usb-serial/devices/ttyUSB0/latency_timer

# 2) Install dependencies
The following dependencies need to be installed

## 2.1) ROS
To install ROS melodic on ubuntu 18 run the following commands:

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

    sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

   sudo apt-get update

   sudo apt-get install ros-melodic-desktop-full

## 2.2) Dynamixel SDK and ROS Controller
Run the following commands to install the remaining dependencies:

    sudo apt-get install -y git cmake python-tempita catkin python-catkin-tools python-lxml xsltproc qt4-qmake libqt4-dev libqscintilla2-dev

Run the following to install the Dynamixel Workbench used for communicating with the motors through ROS:

    sudo apt-get install ros-melodic-dynamixel-sdk

    mkdir ~/catkin_ws && cd ~/catkin_ws

    mkdir src && cd src

    git clone https://github.com/Aagaard915/DB-Alpha-Bachelor.git

    cd dynamixel-workbench-msgs && git checkout f91ae7dbd5d368a3121ca5bb901771b2e6471c01

    source /opt/ros/melodic/setup.bash

    source /home/user/catkin_ws/devel/setup.bash

Note that user may have to be changed to the username of the user.

In order to add the above command to your .bashrc use the following command:

    gedit ~/.bashrc

and add the following in the end of the file:

    source /opt/ros/melodic/setup.bash

    source /home/user/catkin_ws/devel/setup.bash

Note that user may have to be changed to the username of the user.

Finally, compile the dynamixel ros controller:

    cd ../.. && catkin build


Enjoy.
