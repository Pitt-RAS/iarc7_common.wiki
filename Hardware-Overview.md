# Frame

A good description of our current frame can be found in our 2016-17 technical postmortem [here](http://pittras.org/projects/2017-iarc/2017/08/05/update-iarc-technical-postmortem.html#mechanical).

# Propulsion

The design process for our propulsion system actually starts with everything that's not the propulsion system; what that means is that we design our propulsion system to carry the payload we need instead of selecting sensors that fit within a payload limit set by our propulsion system.  The current drone (the one that flew at competition in 2017, known as v1.0) weighs slightly over 5kg.  The propulsion system we use is purchased from [KDE Direct](https://kdedirect.com), and is described further in [this blog post](http://pittras.org/reviews/projects/2017-iarc/2017/08/02/iarc-kde-review.html).  Not mentioned in that blog post is that the props we currently use are 12x6 APC propellers.  We have a variety of different sized batteries we can use that provide different flight times and different internal resistances.  All of our batteries are 6S1P LiPo batteries.  We have several 8Ah battery packs from MultiStar and ChinaHobbyLine that we use, as well as several 5200mAh batteries from Tattu that we use in pairs in parallel.  The propulsion system is entirely opto-isolated from the computers and sensors, so the high-voltage transients caused by our motors and ESCs do not effect our sensitive electronics.

# Computation

In the Google drive folder you will find [this document](https://www.draw.io/?state=%7B%22ids%22:%5B%220B-WPRPndMAvmRl8wdlVoVjRoamc%22%5D,%22action%22:%22open%22,%22userId%22:%22107137912002732402848%22%7D#G0B-WPRPndMAvmRl8wdlVoVjRoamc) (make sure to open the document with draw.io) which describes the flow of communication and control of the quad-copter. If you have not already read the [Software Overview](https://github.com/Pitt-RAS/iarc7_common/wiki/Software-Overview) I'd suggest doing so before looking at this document. An idea of the ROS nodes will help you understand the diagram marginally better.

On the very left, you see ground control, wifi, and Jetson TX1. If necessary all the ROS nodes will be running on the Jetson TX1. If the wifi connection performs well enough, we could potentially run some nodes on the ground control computer (such as the computationally intensive CV nodes) because ROS does not require all the nodes to be running on the same machine. All of the sensor nodes will be running on the Jetson because all of the sensors will be connected directly to the Jetson (there's a possibility that we could add a micro-controller to add more GPIO and handle the analog I/O more easily but for now we can assume that all sensors will be connected to the Jetson). The sensor nodes will pass their data to game-play and motion nodes to decide what the quad copter will do next.

Once a course of action is decided, this decision will be passed to the flight controller. Flight controllers have a range of complexity but in essence, a flight controller takes in commands and data from sensors (Accelerometer, Gyro, Barometer, etc.) and adjusts the motors to accomplish the command. I found [this source](http://www.tomshardware.com/reviews/multi-rotor-quadcopter-fpv,3828-2.html) to be a good explanation of why they are necessary. Due to the fact that the flight controller just takes commands, it can take input put from a RC drone controller and allow us to control it manually. This is the controller on the bottom right that you see in the Diagram.

Another useful thing to know, are a few modes of flight controllers. A few are Acro, Angle, and Horizon mode. The mode we use is Angle Mode. In angle mode, an orientation command is passed to the flight controller and the flight controller will attempt to maintain this orientation. In acro mode, you will pass the flight controller a rate of rotation for the quadcopter. This is useful for acrobatics because you can't specify a single angle when you want to flip a quadcopter. Instead you want it to rotate at a specified rate. Finally, Horizon mode is a combination of these two.

# Sensors

### Cameras
We have up to 6 cameras facing all directions, which are used for a variety of purposes.  The downward-facing camera is used for localization, tracking roombas, and detecting obstacles.  The side cameras are used both for tracking roombas which are further away and for obstacles detection, and the top camera is used solely for detecting obstacles above the drone.

### IMU (Inertial Measurement Unit)
This sensor is actually part of the flight controller, and contains an Accelerometer, Gyroscope, Magnetometer, and Barometer.  The accelerometer measures acceleration, the gyroscope measures rate of rotation, the magnetometer measures the earth's magnetic field, and the barometer measures the atmospheric pressure.  The accelerometer and gyroscope are used to measure the drone's orientation.  The magnetometer can also be used to measure orientation, and the barometer can be used to measure altitude, but we are not using these sensors.  The magnetometer is not necessarily reliable indoors because of the possibility of stray magnetic fields, and the resolution on the barometer is too bad to be very helpful for our use case.

### Altimeters
We have two time-of-flight laser rangefinders which we use as altimeters.  The first is a LidarLite v2, which gives good measurements from about 0.5m up to several tens of meters, and the second is a VL53L0X, which gives good measurements from 0 up to about 1.5m.

### Contact Switches
We have limit switches triggered by plungers on each of our landing gear, as shown in [this render](http://pittras.org/assets/images/posts/post-update-iarc-postmortem-2017-08-05/switch-assembly-render.png).  These allow us to know exactly when we leave the ground so that we can calibrate a thrust model which can calculate our acceleration from our throttle, battery voltage, and altitude.

### Laser Scanner (RPLIDAR A2)
This is a standard planar laser scanner (essentially a laser rangefinder that takes lots of measurements while spinning very fast) which is used for obstacle detection.