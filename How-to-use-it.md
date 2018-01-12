# How to use it

## Steps

* Start the gazebo simulator with roslaunch baxter_gazebo baxter_mug.launch
* Start additional services: joint trajectory action service, gripper action server in a separate terminal or using a launch file provided. You can roslaunch baxter_manipulation manipulation.launch. Pay attention to the "gravity disabled moment related issues".
* Start MoveIt! using roslaunch baxter_moveit_config baxter_grippers.launch The Baxter MoveIt! configuration folder is not provided you can clone it from here.
* Run the actual demo using rosrun baxter_manipulation manipulation_test joint_states:=/robot/joint_states

