# Steps executed by the robot

* Move to a a predefined position in order to scan the workspace
   * Plan the movement 
   * Execute the movement if plan found

* Perform a scan of the workspace
  * Use the cloud_saver to subscribe to the point cloud topic and save the cloud

* Process the point cloud
  * Clean the cloud to removing additional unnecessary points
  * Filter the cloud using a Passthrough Filter in order to further reduce the zone
  * Search and remove any possible planes in the cloud
  * Perform an Euclidean cluster extraction on the remaining cloud
  * Compute the VFH features of each cloud
  * Perform the recognition on each of the previously computed VFH features

* Pose estimation
  * If a successful candidate has been detected compute its pose
  * If not get back to the previous steps
  * The pose of the object consists of the computed centroid of the successfully detected cluster 

* Move towards the object
  * Plan each movement towards the object
  * Execute each movement