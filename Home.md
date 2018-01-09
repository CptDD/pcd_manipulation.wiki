Welcome to the pcd_manipulation wiki
# About
The repository contains code to manipulate objects from a scene. It uses point clouds
for object recognition. The arm planning is done with MoveIt! and the processing is carried out
with PCL.

# Contents of folders
* baxter_description - contains the urdf of a Baxter robot plus a simulated ASUS Xtion sensor
* baxter_gripper_srv - contains code to open/close grippers of the robot
* pcd_cloud_saver    - contains code to save a pcd from the published topic 
* pcd_processor      - contains code to process the cloud and recognise the object
* baxter_test        - contains code used for tests during development
* beer_bottle        - the Gazebo model of a beer bottle
* baxter_simulator   - contains the Baxter Gazebo related functionalities and the world
* baxter_manipulation- contains the actual flow of the demo

# Installation
* Copy all the folders except beer_bottle into your workspace
* Copy the beer_bottle folder into .gazebo/models folder

# How to use it
* Start the gazebo simulator with rosrun baxter_gazebo baxter_mug.world
* Start additional services: joint trajectory action service, gripper action server in a separate terminal or
using a launch file provided.
You can roslaunch baxter_manipulation manipulation.launch.
Pay attention to the "gravity disabled moment related issues".
* Start MoveIt! using roslaunch baxter_moveit_config baxter_grippers.launch
The Baxter MoveIt! configuration folder is not provided you can clone it from [here](https://github.com/ros-planning/moveit_robots).
* Run the actual demo using rosrun baxter_manipulation manipulation_test joint_states:=/robot/joint_states

