# The "Other controller" Trans-rot controller

As the name suggests, our main idea was to split the main functionality
of moving the robot while trying to maintain its posture into two
different objective controls. To test this controller out, we
implemented two controllers one to control the translation of the robot
as it moves through the field and another one that controls its
rotation.

## Assumptions:

While designing this controller note that the obstacle avoidance wasn't
implemented in this method and the robot navigation depends on the
precise waypoint calculation or addition by the operator. This makes its
control precise, however, with no obstacle avoidance, this can be
managed by adding a greater number of waypoints along the way.

Basically, this controller can be used only in known environments where
we already know the positions of obstacles and doesn't have a Laser
sensor available at our disposal.

## The logic behind the controller:

The controller takes waypoints as input and uses those coordinates to
make the robot reach that coordinate by orienting itself towards the
goal and translating towards it until the distance is reduced close to
zero.

To implement this controller, a few helper functions were created from
scratch to calculate linear and angular velocities and squared distances
and the steering angles for the robot.

As stated before, the robot takes coordinates and assigns them as a goal
for the robot. then it fetches its current state from the ROS topics and
calculates the Euclidean distance and the angle between the robot's
orientation and the goal.

The controller then calls the Rotation controller as shown below...

<br/>

<p align="Center">
  <img src="images/25de9e59876caccce71753df85a32852837a07b1.png">
</p>

<p align="Center"><i> (cropped.... this is not the complete code, refer to python file for full code.) </i></p>

<br/>
<br/>


This function calculates the orientation and applies it to the robot by
publishing its orientations to make the robot align towards the goal
coordinates.

Once the robot is aligned, then the main function uses translation where
it calculates linear velocities and angular velocities to make the robot
reach that coordinate without deviating from its path.


<br/>

<p align="Center">
  <img src="images/c9467f88b1cc9b0aa2a786841111ad518b8a0116.png">
</p>

<p align="Center"><i> (refer to python file for full code...) </i></p>

<br/>
<br/>


The controller itself is easy to implement and provides good results if
the coordinates of obstacles are known. The controller was tested in the
same house model where coordinates were fed to the controller to make it
reach the goal.


<br/>

<p align="Center">
  <img src="images/7a8b25d1f8b251d35d309735d59d25664ab2bc19.png">
</p>

<p align="Center"><i> screenshot from the video </i></p>

<br/>


# 

 <a href="./House-Model-and-SLAM">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Final-words">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>