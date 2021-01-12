# Autonomous Controller (dtu_controller)
***

### ContactController (.cpp)
The contact controller is a class that will handle the control of the drone once the wall is touched. It is a class you can create in one of your other nodes (we use it in the mission node). It subscribes to the rosserial to read from the switch. Initialize it after the creation to set up all the topics. Because you create a ContactController object it is easy to start and stop it from the mission with just a function call.

As the ContactController is sending the flight control values to the DJI remember to stop any other control values before starting the controller. The controller runs until stopped or if contact is lost. In that case no more values are sent, therefore you should monitor the status of the controller while in use.

As the controller runs on callbacks it is important to remember keep ROS spinning from the node that is handling the contact controller object.

When disengaging the controller will set the reference to 0 degrees to make the transition to the regular controller smooth.

If contact is lost (switch not pressed) the controller will pitch forward to regain contact for up to 1 second. If contact is not made within 1 second the controller stops and status is changed to reflect this.

### Position control
Position control is handled by simple PID controllers on X, Y, Z and yaw. It uses the DJI control value topic that accepts X and Y displacements, Z-velocity and Yaw-rate.

### Wall estimation (RANSAC)

### Missions