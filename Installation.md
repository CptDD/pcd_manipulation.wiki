# How to setup/install the functionalities present in this repository

The demo assumes that you have all the required components necessary for ROS, Baxter, Gazebo, MoveIt!, etc.

## 1) If you have the required components and a catkin workspace
* Copy all the packages packages(folders) from the repository except beet bottle, pics and cafe_table into your workspace
* Copy the beer_bottle folder into the hidden folder .gazebo/models
* Copy the cafe_table folder into the hidden folder .gazebo/models
* catkin_make your workspace

## 2) If you do not have the components 
* Install the required components
  * [ROS](http://wiki.ros.org/indigo/Installation/Ubuntu)
  * [Gazebo](http://sdk.rethinkrobotics.com/wiki/Simulator_Installation)
  * [http://sdk.rethinkrobotics.com/wiki/MoveIt_Tutorial](MoveIt!)
  * [Baxter dependencies](http://sdk.rethinkrobotics.com/wiki/Workstation_Setup)

* You have to create a catkin workspace using 
* Follow the steps from 1) 
