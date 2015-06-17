We are using a slightly modfied version of the [[darwin_gazebo package | http://www.generationrobots.com/en/content/83-carry-out-simulations-and-make-your-darwin-op-walk-with-gazebo-and-ros ]] by generation robotics.

Starting the simulator
{{{
#!shell

roslaunch robotis_op_gazebo darwin_gazebo.launch 
}}}

Wait until all controllers are loaded, then press the play button in Gazebo.

To start the walking demo
{{{
#!shell
rosrun darwin_gazebo walker_demo.py
}}}

Furthermore, you can control the robot similar to the real robot (see [[controlling the real robot | https://github.com/ROBOTIS-OP/robotis_op_framework/wiki/Operating-the-robot]
