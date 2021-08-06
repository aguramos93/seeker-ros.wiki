## Getting started with Seeker 10 v2

1. First, we need to connect Seeker to our PC via USB-TTL. You can download the manual from [FoxTech webpage](https://www.foxtechfpv.com/seeker-10-v2-hd-10x-optical-zoom-camera-with-3-axis-gimbal.html).

2. After that, we need to connect the micro-HDMI port of the camera to another USB port of our PC using a micro-HDMI to HDMI cable and a USB to HDMI adapter, something necessary to see the streaming of the camera.

3. Now we need to power on the camera by connecting it to a 3S / 4S LiPo battery.

4. Once we have done this, we can see the video stream launching the next command:

```
$ roslaunch seeker_ros video_stream_opencv.launch
```