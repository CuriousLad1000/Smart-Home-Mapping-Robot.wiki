# House Model and SLAM

To design the environment for our robot to navigate in, a model was
created based on the measurements.

<br/>

<p align="Center">
  <img src="images/2b0d925fb4213d565c159418a57253b1b55e6e20.png">
</p>

<p align="Center"><i> fig. 15: house blueprint used to design model in Gazebo </i></p>

<br/>


This approximate model was used to scale this model using a model
builder in Gazebo to create a 3D replica of the house. Some furniture
was also added as an obstacle for the robot.

To Implement SLAM, we used the Karto, one of the SLAM techniques
provided by the ROS. This technique generates a make based on the LIDAR
readings and the movement of the robot in the unexplored environment.
fig. 16 shows the Rviz environment that visualizes the process of
implementing SLAM.


<br/>

<p align="Center">
  <img src="images/12f31486f361d01a0992759fecae52e5d7442e94.png">
</p>

<p align="Center"><i> fig. 16: Ongoing SLAM process by the robot. </i></p>

<br/>

Figure 17 shows the final map of the house created by our robot.


<br/>

<p align="Center">
  <img width="640" height="380"  src="images/5c701e6b1f02a3e5e281e2a4a1683950c9692b07.png">
</p>

<p align="Center"><i> fig. 17: Final SLAM map created by our smart robot. </i></p>

<br/>

Now, Let's take a look at another implementation of the controller with
which we can control the Unicycle robot without implementing the
omnidirectional controls.



# 

 <a href="./Testing-controller">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./The-Other-controller">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>