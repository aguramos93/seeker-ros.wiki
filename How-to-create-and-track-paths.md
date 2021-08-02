## How to create and track paths

### How to create a path

1. First, you need to run the save waypoints script:

```
rosrun seeker_ros save_waypoints.py
```
and name the file where waypoints are saved.

2. Second, in other terminal launch `seeker.launch` several times with different angles saving each waypoint by pressing Enter in the first terminal.

By this way, a path file `.yaml` is created in the `/plans` folder.

You can also create or change paths by modifying the `.yaml` directly.

### How to track a path

Once you have a path file, you only need to launch

```
roslaunch seeker_ros path.launch
```
to track the path. Note that the file saved and used by default is `wp_default.yaml`. 
