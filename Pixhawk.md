# Introduction

IARC 2017-2018 uses a Pixhawk 1 with custom firmware.

## Parameter Backup and Restoration

QGroundControl allows parameters to be backed up to a .params file from the parameters menu. However restoration can take as many as 3 to 4 attempts. [This](https://github.com/PX4/Firmware/issues/5328) PX4 Firmware issue discusses and mentions that its fixed which doesn't appear to be true. See the relevant [QGroundControl issue](https://github.com/mavlink/qgroundcontrol/issues/3951) that says it isn't fixed yet.

Parameter files contain airframe data and such so in case of system failure a backup can be restored.

## Setting up a Pixhawk

Below is a step by step of how PX4 is configured.

**Note:** Pressing the "apply and restart" button from the airframes selection resets the airframe even if you didn't change it and you have to start calibration over.

* Airframe: Generic Quadrotor X
* Autopilot Orientation: ROTATION_ROLL_180
* Accelerometer, Gyro, Mag calibration done as normal
* Radio done as usual
* Flight Mode: Kill-CH7, Offboard-CH6, Mode-CH5, FM1-Stab, FM2-Stab, FM6-Acro

   Channel 6 is used for offboard because the Switch A on the Taranis is finicky so it wouldn't always select flight modes properly.