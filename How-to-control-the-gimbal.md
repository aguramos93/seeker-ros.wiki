### How to control the gimbal

To control the movement of the gimbal we can use two modes:

1. Mode 1: speed mode
2. Mode 5: angle mode referenced frame (by default)

To control the gimbal in the speed mode we have to launch it with mode = 1 and indicating the speed to rotate in Euler angles yaw, pitch and roll (deg/s). For example:

```
$ roslaunch seeker_ros seeker.launch mode:=1 yaw:=10 pitch:=20
```

rotates the gimbal in yaw angle at a speed of 10 deg/s and in pitch angle at 20 deg/s.

To control the gimbal in the angle mode we only have to indicate the Euler angle in deg we want to rotate. For example:

```
$ roslaunch seeker_ros seeker.launch yaw:=90 roll:=45
```

rotates the gimbal in yaw angle 90 degrees and in roll angle 45 degrees, referenced in the own frame of the gimbal, that means, in the local referenced frame FLD (Front: X positive, Left: Y positive, Down: Z positive).

Note that launch seeker without parameters center the gimbal in its local (0, 0, 0) by default.
