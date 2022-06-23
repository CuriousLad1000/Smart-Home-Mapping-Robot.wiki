# Unicycle variant of the wall following controller:

The controller was implemented by following the advice from the
Robotics lecture where we saw how we can make an arbitrary point in
front of the robot into our virtual omnidirectional robot and control
it by multiplying our controllers to an inverse H matrix.

Even though the task seemed simple enough, many challenges needed to
be solved before implementing it. This mainly included fetching the
Ranges data from the LIDAR sensor and then positioning each range
reading with respect to the robot's centre. Also, the parameter tuning
took a bit of effort to make it work.

## Controller theory:

Controlling a Unicycle robot is not as easy as controlling an
omnidirectional robot.

The unicycle robot follows the differential drive kinematics.

<br/>

<p align="Center">
  <img src="images/e233a61ac2727eb75bf5b35692e6a8622d6a636d.png">
</p>

<p align="Center"><i> fig 1: Equations of differential drive robot </i></p>

The robot has three parameters that need to be controlled completely
to make the robot controllable. In fig. 1 we can see the equations
motion of differential drive robot where px, py tells the position of
robot and theta tells its current orientation.

Here, v is considered as its linear velocity and omega as the angular
velocity.

To ensure the robot is controllable, we perform a controllability
analysis and we can observe that even though the robot is
controllable, however, posture stabilization is a different story. It
is not possible to locally stabilize the equilibrium with a linear
pure state feedback controller.

## Assumptions:

While designing this controller we are not considering the robot's
orientations which will reduce the complexity of the controller. We
are only going to make the robot reach the assigned coordinates.

## The logic behind the controller:

To make the unicycle robot controllable, we assume an arbitrary point
in front of the robot at a distance L.


<br/>

<p align="Center">
  <img src="images/d3d4801edcd957313ed811a19f73a8d739b076af.png">
</p>

<p align="Center"><i> fig 2: point assumed in front of the robot. (src: lecture11_AUT-710) </i></p>

<br/>

In figure2, the point at (sx, sy) can be viewed as a Single Integrator
model and we can apply omnidirectional control to this point. This
will indirectly control the robot and the robot will follow the point.


<br/>

<p align="Center">
  <img src="images/eaf7b2a101a89284ac2c8a2e5d7f11285c517767.png">
</p>

<p align="Center"><i> fig 3: equations for manipulation of the SI point. (src: lecture11_AUT-710) </i></p>

<br/>

The only drawback of this technique is that the actual robot will
never reach the desired point and there will always be an error of
length L. We can reduce the error by reducing the distance of the
arbitrary point from the centre of the robot, however, this will end
in increasing the values of omega and can cause damage to the robot.

## Trajectory tracking

Now that we understand the way of controlling at least the position of
the robot, we can improvise this basic controller and use it for
trajectory tracking.


<br/>

<p align="Center">
  <img src="images/306a5013720c0242326d4a91b61d7ea16708ae6b.png">
</p>

<p align="Center"><i> fig 4: Trajectory tracking of SI point by inverting H matrix. (src: lecture11_AUT-710) </i></p>

<br/>

To track the trajectory, we follow the same initial steps, that is to
calculate the distance errors in ux and uy by subtracting the goal
positions from current positions and then multiplying it with the
controller's gain (which should be positive). Following this strategy,
we can calculate our go-to goal tracker and then multiplying it with an
inverse H matrix will give us the final controlling values.


<br/>

<p align="Center">
  <img src="images/485d30555712e7d754ec564b2237dfc0006bbd80.png">
</p>

<p align="Center"><i> fig 5: Trajectory tracking of SI point by inverting H matrix. (src: lecture11_AUT-710) </i></p>

<br/>

Note that by following this strategy, the robot's orientation doesn't
converge to the final orientations.

### Code implementation of Go to Goal:


<br/>

<p align="Center">
  <img src="images/f1243a1414a290bf8defd6068852e778586cfe5d.png">
</p>

<br/>

and then, we created a function for inverting H and returning new calculated controller inputs.


<br/>

<p align="Center">
  <img src="images/eb585405245e02e72241af4efa869a2fc74af7a3.png">
</p>

<br/>


<p align="Center">
  <img src="images/36efd8803015dc6870b404f847a4cceb1c93c026.png">
</p>

<br/>
<br/>

Finally, in the main loop, we apply these new calculated values



# 

 <a href="./Controller-Designing-logic">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>