= Installation =
**Note: this is a preliminary version.**


== ROS ==
The robot is shipped with Ubuntu 12.04 LTS, the latest ROS version supported is [[ROS Hydro | http://wiki.ros.org/hydro/Installation/Ubuntu]]. To install ROS Hydro, run the following commands in the terminal
{{{
#!bash
wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get install ros-hydro-desktop
NOTE: You may get a prompt about hddtemp when you do the install below: you can safely answer no to the prompt if you are not installing on an actual OP2.
sudo apt-get install ros-hydro-effort-controllers ros-hydro-joint-state-controller ros-hydro-joint-state-publisher ros-hydro-turtlebot-teleop ros-hydro-controller-manager ros-hydro-imu-sensor-controller  ros-hydro-position-controllers 
sudo rosdep init
rosdep update
echo "source /opt/ros/hydro/setup.bash" >> ~/.bashrc
echo "LC_ALL="C"" >> ~/.bashrc

source ~/.bashrc
source /opt/ros/hydro/setup.bash
sudo apt-get install python-rosinstall

}}}
Afterwards, create a [[Catkin Workspace | http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment#Create_a_ROS_Workspace ]]:
{{{
#!bash

mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin_make
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
}}}

Now, you can clone the ROBOTIS OP 2 ROS packages from Github:

{{{
#!shell
cd ~/catkin_ws/src
git clone https://github.com/ROBOTIS-OP/robotis_op_common.git
git clone https://github.com/ROBOTIS-OP/robotis_op_launch.git
git clone https://github.com/ROBOTIS-OP/robotis_op_ros_control.git
git clone https://github.com/ROBOTIS-OP/robotis_op_framework.git
git clone https://github.com/ROBOTIS-OP/robotis_op_camera.git
}}}

Before builing and running the packages we need to set up some configurations.


Copy Finddarwin_lib.cmake from ~/catkin_ws/src/robotis_op_framework to /usr/share/cmake-2.8/Modules 

Add the follwing line to /etc/security/limits.conf to enable real time priority
robotis                hard    rtprio         31 

We need to set the the permission to access the CM740 board.
{{{
#!shell
sudo usermod -a -G dialout robotis 
}}}


Now, you can [[simulate the Robotis OP2 in Gazebo]].
If you want to control the real robot, you have to [[Installation of ROS on the robot | install ROS on the robot]] and [[setup the network]].