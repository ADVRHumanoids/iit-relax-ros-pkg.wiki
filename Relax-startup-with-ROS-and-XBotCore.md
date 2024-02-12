# Relax startup with ROS and XBotCore

## Preliminaries
-  [Switch on](https://github.com/ADVRHumanoids/iit-relax-ros-pkg/wiki/Relax-Startup) robot with `autonomous` mode. 
- Optional To remove safety avoidance collision of the base, check https://github.com/ADVRHumanoids/iit-relax-ros-pkg/wiki/Relax-Startup#remove-safety-base-collision-avoidance
Note that when on, the safety collision avoidance of the base, if engaged, other than stopping the base, will shut down also the ecat_master (so you will need to run it again togheter will xbot and your plugins)
- Connect your pc to the MIR wifi (MiR_202303115 - password is D3A5L9h8G9yIpsTl)
- Identify robot ip. As today is `192.168.12.77`, and pc user + pc name is `embedded@relax-pc`, pass is the usual one

- Set the ROS stuff on your pc (or the pilot pc):
   ```
   export ROS_MASTER_URI=http://192.168.12.77:11311
   export ROS_IP=<your_ip>
   ```
   you can put these in your `~/.bashrc` for your convenience. Check that mir ip is that one for the `ROS_MASTER_URI`  
   Also be sure that `<your_ip>` is the ip given from the wifi connection with mir, and not something else

- **Optional**
 To remove safety avoidance collision of the base, check https://github.com/ADVRHumanoids/iit-relax-ros-pkg/wiki/Relax-Startup#remove-safety-base-collision-avoidance  
  Note that when on, the safety collision avoidance of the base, if engaged, other than stopping the base, will shut down also the ecat_master (so you will need to run it again togheter will xbot and your plugins)

- ssh to robot: `ssh -X embedded@192.168.12.77`. (to be done in **three** different terminals)
  **Note**: ip is different from the ip of the GUI (which is `192.168.12.20` as today)
  1. `ecat_master`
  2. `xbot2-core --hw ec_idle` (idle when you do not need arm, otherwise put `ec_pos`, `ec_imp` as necessary
  3. `mon launch mir_driver mir.launch`

- Send velocity commands to the platform through the `/cmd_vel` topic, see status echoing `/odom`
  **WARNING** following these instructions, you will not have the safety stop if obstacles are detected (*todo* can we have instead??) 

