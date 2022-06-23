## Trajectory Tracking by following Layered architecture

To navigate the robot indoors we had to define a few waypoints inside
the house where we want our robot to create the SLAM map. Usually, there
are some algorithms that are used to explore an unexplored territory
such as the random walk and Dijkstra algorithm which are also usable in
this case. However, we choose to define a few waypoints inside to house
for the robot to get a detailed picture of the house.

A layered architecture follows the following logic:

At high level, we refine our exploration logic as discussed before,
based on that we have generated a few waypoints.

<br/>

<p align="Center">
  <img src="images/eedc7322639794619f883e90ee4bf95be0533c32.png">
</p>

<br/>
<br/>

The waypoints are fed to the controller one by one.

Finally, the tracker is used to make the robot track that waypoint and
reach that coordinate. Then, the next waypoint is fed and this way, the
robot explores the entire area.

### Code implementation:


<br/>

<p align="Center">
  <img src="images/0eb507897d7fa367c61acf0aded7e2eaab99ad69.png">
</p>

<br/>
<br/>

The function takes X and Y coordinates and feeds them to our collision
avoidance system to make the robot reach the waypoint while exploring
the area.



# 

 <a href="./Controller-Designing-logic">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Testing-controller">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>