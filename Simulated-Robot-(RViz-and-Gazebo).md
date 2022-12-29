After cloning this repo (current to-use branch: **devel_release**)

# Initial Config
```
set_xbot2_config [...]/iit-relax-ros-pkg/relax_config/relax_arm_basic.yaml 
```
and source this repo with the usual ```source [...]/devel/setup.bash```

## RViz only
**First terminal** (rviz visualization)
```
roslaunch relax_urdf relax.launch
```
**Second terminal** (xbot)
```
xbot2-core --hw dummy
```

## With Gazebo
**First terminal** (gazebo)  
*Note*: it is necessary to install this: `sudo apt install ros-$ROS_DISTRO-mir-gazebo`
```
roslaunch relax_gazebo relax_world.launch
```
**Second terminal** (xbot)
```
xbot2-core --simtime --hw sim

```
**Third terminal** (rviz visualization)
```
roslaunch relax_urdf relax.launch
```


## Optional
XBot Gui (in practice to run always)
```
xbot2-gui
```

Cartesio (Cartesian control, it will use the config file in ```[...]/iit-relax-ros-pkg/relax_cartesio/relax_arm_stack.yaml``` )
```
roslaunch relax_cartesio relax_arm.launch
```

