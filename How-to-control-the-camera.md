### How to control the camera

To control the camera commands of Seeker we have the next list of parameters to use:

| Command | Description |
| ------------- | ------------- |
| zoom_out  | Decrease the zoom of the camera  |
| zoom_in  | Increase the zoom of the camera  |
| stop_zoom  | Stop the zoom of the camera  |
| focus_out  | Decrease the focus of the camera  |
| focus_in  | Increase the zoom of the camera  |
| stop_focus  | Stop the zoom of the camera  |
| photo  | Take a photo  |
| start_video  | Start to record a video  |
| stop_video  | Stop to record the video  |
| invert  | Invert record state  |
| switch  | Switch between photo and video modes  |

For example, to take a photo we command:

```
$ roslaunch seeker_ros seeker.launch camera:='photo'
```

In the cases we want to command a zoom we can also send the time we want to do it (1 second by default). For example:

 ```
$ roslaunch seeker_ros seeker.launch camera:='zoom_in' time:=0.5
```

increase the zoom during 0.5 seconds.