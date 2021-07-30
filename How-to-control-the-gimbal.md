### How to control the gimbal

To control the movement of the gimbal we can use two modes:

1. Mode 1: speed mode
2. Mode 5: angle mode (by default)

To control the gimbal in the speed mode we have to launch it with mode = 1 and indicating the speed to rotate in Euler angles yaw, pitch and roll (deg/s). For example:

```
$ roslaunch seeker_ros seeker.launch mode:=1 yaw:=10 pitch:=20
```

rotate the gimbal in yaw angle at a speed of 10 deg/s and in pitch angle at 20 deg/s.