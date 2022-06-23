## Testing the controller:

During the development of the Collision Avoidance system, we tested it
under various situations and created improvements based on the
environment.

<br/>

<p align="Center">
  <img src="images/d0e7e3e2e0d4380aefe377819b61b182c4c86d72.png">
</p>

<p align="Center"><i> fig 10: Gazebo simulation of Test field for CA system. </i></p>

<br/>

During the testing phase, some graphs were plotted to observe the
position accuracy and the velocities shown in fig 11 and fig 12
respectively.


<br/>

<p align="Center">
  <img src="images/e77e059648c760128ff4ce9039ec10f602f432d7.png">
</p>

<p align="Center"><i> fig. 11: Robot State positions in x,y and orientation </i></p>

<br/>


<br/>

<p align="Center">
  <img src="images/b47d8970604edbf62aa4406e32d22dde3cc9484c.png">
</p>

<p align="Center"><i> fig. 12: Robot's velocities in X, Y and angular z (omega) </i></p>

<br/>

From the position and velocity graphs, we can observe that the robot
starts from the initial position of 0,0 and stops at 5,0. From the
graphs, we can also observe the sudden spikes in omega and the theta
values dues to the unavailability of the posture control. The angular
speeds can be reduced to reduce the spikes by further tuning the
velocity parameters.


<br/>

<p align="Center">
  <img src="images/35ecf1bb43a62b2198c243d8edd0b4acfd8c3fe1.png">
</p>

<p align="Center"><i> fig. 13: ROS Topic Graph showing the relation between different nodes. </i></p>

<br/>

## Running the controller on the actual house model:

In order to run the controller, the parameters were further tuned to
make the controller usable in tight spaces. The code file is attached
with the resources.

Here, we will discuss the controller's performance and its limitations
while working in a narrow space.


<br/>

<p align="Center">
  <img src="images/01858bdf7e55929564d2d928421c0808aa5c5128.png">
</p>

<p align="Center"><i> fig. 14: My house model, with three rooms, a shower, a common area and balcony and some random furniture. </i></p>

<br/>


Figure 14 shows the gazebo model of my home which is discussed later. We
used this model as the area for our robot to navigate through and map.

## Challenges:

Unlike the test case where we made the robot navigate practically an
open field with much more flexibility, this house model proved to be
challenging despite implementing the collision avoidance controller on
the SI model.

As discussed before, one of the problems we faced was tuning the
parameters and conditions such that the robot is able to detect the door
and move through it instead of activating the wall-following behaviour
and going around the boundary of the house model.

To do this, we divided the 360-degree sensor zone into four quadrants
and further created sensor fields restricted to a single side of the
robot like 0 to 180 sensors corresponding to the left side of the robot
and 181 to 360 reading corresponding to the Right side.

By doing this we made the robot aware of whether the wall is on its left
or right and if the mean of the left side drastically reduces, that
means there's a door to its left and it should bypass the wall following
controller and activate go to goal controller.

Another challenge was to make sure the robot doesn't get stuck in the
doorway due to the dsafe distance and epsilon values being larger than
the gate itself, which would trigger the obstacle avoidance controller.
Again, in this situation the Front sensor zone checks for the mean
values from the sensor and sees if there's no drop in the sensor
readings and the drop is detected from the left and right zones, it
means there's a door in front of the robot, bypass the avoidance
controller and move through it. Such small tricks were implemented to
make sure the robot was able to navigate through the house and map it
without colliding with the furniture or the walls.

Overall, the controller performed decently, which wasn't perfect, there
were times when the controller either got stuck or started following the
wrong wall which caused a challenge, but further tweaking might make the
controller more robust to such anomalies.



# 

 <a href="./Trajectory-Tracking-Layered-architecture">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./House-Model-and-SLAM">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>