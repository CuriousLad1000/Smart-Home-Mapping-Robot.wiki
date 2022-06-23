## Controller Designing logic and states switching:

Converting the sensor readings to coordinates: (computing xo from readings)

To compute the obstacle distances, point coordinate xo, we had to
compute xo in terms of world coordinate frame {W}.

The LIDAR sensor returned the values from 0 to 3.5 meters we restricted
it to approximately 1 meter since we didn't require any more than that
(\~0.99) from the centre of the robot's body. There was a total of 360
sensor readings in total that were 1 degree apart covering the entire
360 degrees around the robot in the X-Y plane.

Considering that the sensor's readings were in sensor frame {S}, we had
to calculate its position in the world frame. Using the transformation
equation in fig. 6, we were able to convert the readings successfully.

<br/>

<p align="Center">
  <img src="images/e9f3f9f732a7f054c68ad823cc037c5d443b8eb9.png">
</p>

<p align="Center"><i> fig.6, Equation to convert sensor coordinates to world coordinates. </i></p>

<br/>

In the code, we created a function to handle this rotation matrix
transformation for each sensor with respect to its position in the
robot's body frame, and then the robot's position with respect to the
world frame.

Here, X<sub>o</sub><sup>S</sup> is considered as the sensor readings and X<sub>o</sub><sup>B</sup> is
assumed to be \[0 0]<sup>T</sup> that is the sensor's
position is at the centre of the robot's body. θ<sub>s</sub><sup>B</sup> is taken
as around 1 degree considering we have 360 sensors and 360 degrees.

The function returns X and Y values of all 360 sensors representing the
obstacle's location in the world coordinate frame.

### Code implementation of sensor processing:

We created a function that takes sensor distances, robot's current
position and orientations and gives out the locations of the sensor's
current position with respect to the world frame.


<br/>

<p align="Center">
  <img src="images/d6044f7354e22f2664390860b24f6226d1d0ba01.png">
</p>

<br/>


<p align="Center">
  <img src="images/d6044f7354e22f2664390860b24f6226d1d0ba01.png">
</p>

<br/>
<br/>

*The rotation matrix calculation function is used as a helper function to calculate the sensor point's location*

## Obstacle avoidance controller

To implement the wall-following behaviour, we first created the control
for the obstacle avoidance with multiple sensor points. Following the
idea from the lecture, we took all the points and then considered their
weighted average to calculate the Uavo for all sensor readings.


<br/>

<p align="Center">
  <img src="images/514b1e6fd61a5b9565fc0df11c4f6f401e28c9ed.png">
</p>

<p align="Center"><i> fig. 7, Simple multi-sensor obstacle avoidance calculation. </i></p>

<br/>


After creating the obstacle avoidance, we applied that to the
calculation of the wall following the behaviour of the robot.

### Code implementation of Obstacle avoidance:

The function calculates the avoidance parameters based on the sensor
readings. Follows the logic explained above and multiplies control input
with an assigned weight value.


<br/>

<p align="Center">
  <img src="images/2a488a64d3b4b3a93d4235b9bfb0cafab2e29d84.png">
</p>

<br/>
<br/>

## Wall following controller

The following approach was implemented while calculating the Uwf c and
Uwf cc.

To calculate the Uwfc and Uwfcc, multiply the Uavo with the matrix and
the wall following gain as shown in fig. 8.


<br/>

<p align="Center">
  <img src="images/715dc814736c558e0d631fd78a1de1f0550ed62b.png">
</p>


<p align="Center"><i> fig 8, formula to calculate the Uwfc and Uwfcc. </i></p>

<br/>


In the code, simply multiplying the matrix with the Uavo and multiplying
it with Kwf gain makes it usable.

We return these values to the main function where different conditional
flags are set which decides which controller to activate.

The condition to activate these controllers is simple as shown in fig.
9. When the angle between the Ugtg and Uwfc is less than 90 degrees then
we use Uwfc else use Uwfcc.


<br/>

<p align="Center">
  <img src="images/a3b4596433188a1409ec12d6010aaf8956baaac8.png">
</p>

<p align="Center">
  <img src="images/715dc814736c558e0d631fd78a1de1f0550ed62b.png">
</p>

<p align="Center"><i> fig 9, Controller switching logic. </i></p>

<br/>


### Code implementation of Wall following controller:

This function will calculate bot Ucf and Uccf based on the Uavo's state
and which controller is used are decided by the conditional flags set in
the main function.


<br/>

<p align="Center">
  <img src="images/996fbf90b6a2ed27a726edc3a599a9918a381038.png">
</p>

<br/>
<br/>

Finally, Once all omnidirectional controllers for the SI point were
created, we set the flags and conditions to trigger each controller.
Note that all control parameters are calculated beforehand, but the one
that needs to be applied is decided by the control conditions.


<br/>

<p align="Center">
  <img src="images/92c870f9b7870c554502537512e22fd43abdd1b3.png">
</p>

<br/>
<br/>

*Controller parameters are calculated beforehand and multiplied with an inverse H matrix only after a condition is triggered.*


<br/>

<p align="Center">
  <img src="images/f52732d98e1439127ee5dd86fcfce06a6ea0ce21.png">
</p>

<br/>
<br/>

Conditions are calculated based on the states shown in fig 10.


<br/>

<p align="Center">
  <img src="images/cb7a86d253247332aba75f1e0c4651260cab2d98.png">
</p>

<p align="Center"><i> fig 10: State switching for unicycle collision avoidance. (src: lecture12_AUT-710) </i></p>

<br/>


Other than this, to make the controller usable inside narrow spaces, a
few more tricks had to be implemented. Including the calculation of
different zones around the robot to make the robot aware of which side
of the wall is it moving on.


<br/>

<p align="Center">
  <img src="images/f7b28ff44f7441ae92e91783aed568f64608e334.png">
</p>

<br/>
<br/>

This helped in reducing anomalies that occur while navigating through
the tight spaces such as getting stuck between doors, because the robot
had to maintain its safe distance, sometimes the robot couldn\'t move
through the doors due to the safe zone being bigger than the door's
width, this trick was also implemented to detect doors and bypass
conditions where it starts avoiding and detecting it as the obstacle.



# 

 <a href="./Controller-Theory">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Trajectory-Tracking-Layered-architecture">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>