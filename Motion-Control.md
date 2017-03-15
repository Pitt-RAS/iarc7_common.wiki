# Motion Control Basics

Motion control is the same as any type of control except we're specifically controlling motion. Most controllers act the same way, calculate the error and work to decrease the error until it is 0.t The error is the difference between where you want to be and where you are.

# iarc7_motion
Now we need to breakdown the files in the node to understand how we achieve this.
## Acceleration Planner.cpp
## LowLevelMotionController.cpp
## PidController.cpp
## QuadTwistRequestLimiter.cpp
## QuadVelocityController.cpp