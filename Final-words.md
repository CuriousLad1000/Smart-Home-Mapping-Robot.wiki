# Conclusion:

Despite many challenges, both of the controllers were successfully
implemented. The Idea I had in my mind of implementing the controllers
and creating a SLAM map on a model of my house was successful. I learned
a lot of new things like building and configuring the models for ROS and
Gazebo and making new kinds of controllers and the kind of real-world
issues we may face while deploying a tried and tested controller. Though
the controllers are not perfect, they can be made more robust but
implementing a few more techniques and tweaking the gain, weights,
range, velocity etc... parameters. Tuning plays a major part in
deploying a controller successfully and it becomes better and better
with experience.

For controllers, we will say both have their advantages, where the
Trans-Rot controller provides precise movement in a known environment
and becomes completely useless in an unexplored environment. The
collision avoidance controller following a point SI model works decently
well provided parameters are properly tuned. The controller works well
in an unexplored territory due to a collision-avoidance system but due
to lack of posture control, it can't follow the trajectory precisely,
but guarantees that it will reach the target coordinate (with some error
L).


# 

 <a href="./The-Other-controller">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 