# Relax usage notes
*As now these are just notes, they have to be checked, including grammar issues*

Official MIR documentation is [here](https://supportportal.mobile-industrial-robots.com/support-files/manuals/html/en/mir250_user_guide_1.4/content/_resources/pdf/mir250%20user%20guide%201.4_en.pdf).   
In the official doc there are photos and better explanations, so please refer to it first. This wiki is just a recap to help you refresh quickly what you have learnt from the official doc.

## Switch on the MIR platform
Switch buttons for the platform are in the bottom left part.  
1. To switch on, press the power button (the right one among the three)  

   **Note**
   If it does not switch on, see [cold startup](#cold-startup) section

2. Choose your mode by rotating the key (**manual** - right or **autonomous** - left)

3. Connect your pc to the MIR wifi (`MiR_202303115` - password is `D3A5L9h8G9yIpsTl`)

4. Visit the web GUI at [http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00](http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00)  
  **Note** If link does not work, check the ip address of the link itself; 
  **Note** If you're asked for credentials, they are `admin` `admin`

5. Unrelease emergency button (press blinking blue + release red one). Take care that if obstacles are detected, the robot will not start. 


### Cold Startup
From official doc:
> If the robot has been inactive for more than a week or if its battery
> percentage has been below 5% for more than four hours, the battery goes into
> Power save mode, which disables the power to the robot—see Battery
> storage on page 69.
> To disable Power save mode, disconnect the battery connector for 30 seconds
> and then reconnect it and wait 30 seconds before turning on the robot, or
> connect a MiR cable charger to the robot.

To disconnect the battery:
1. Remove the platform back cover. There are two "mechanical" buttons to keep pressed while removing it. Please do not pull without pressing the buttons to avoid damage
2. There is a gold pommel to rotate. Rotate it **clockwise** to release the battery lock 
3. Pull down the lever, such that the connector will detach
4. Pull up the lever to reconnect the battery
5. Do not forget to lock the battery lock by rotating the gold pummel **counterclockwise**

## Robot switch off
1. Keep power button pressed for three seconds.
2. It will start blinking red. Wait until all lights are off

## Recharge the battery
When you finish your experiment, please check the battery status. If it is low, it is nice to connect it to the charger for next person that will use the robot.  
1. As today, the power supply is in the not locked wardrobe at the end of the room. Be sure to take the MIR one (it has a handle on the top) and not the Centauro one (which has a label _centauro_ on it).
2. Remove the back cover by pressing the two buttons. Localize the plug on the right part
3. Is it ok to keep the battery connected to the robot while charging (**todo** it _should_ remain connected or is it not important?)  
4. **todo** check for other setup on the power supply or some other safety rules, or other things I forgot to mention

## Manual-Autonomous Mode
- Select your mode (key on the right bottom of the robot, **manual** - right or **autonomous** - left)
  Manual is necessary for moving the robot through the web GUI, for other stuff (like xbot and arm usage) use autonomous
- Connect the pc to the robot through the web gui (you can use the pilot pc but also your personal pc). 
- Check if the restart button should be pressed. If so, it will blink blue. 
  The restart button is on the yellow emergency case usually lying on the platform. It should blink blue. Press it. (so it **is not** one of 
  the three buttons in the bottom left part of the robot
- Enjoy!

## Remove safety base collision avoidance
**Take care to not hit people or objects**
- On the web gui, run the test fortress script. Leds around the base should pulse blue-purple-yellow wave.

## Web Gui Info
gui is at [http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00](http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00)

## Control the RELAX using the Tactile Robots GUI

- Power on the robot and follow the instruction above to make it start and to be able to interact with it in unsafe mode.
- Access the embedded RELAX PC using ssh and start the following processes:

    1. MIR drivers to allow ROS communication from the MIR to the RELAX embedded PC: 
    ```
    ssh -X embedded@192.168.12.77
    mon launch mir_driver mir.launch
    ```
    2. Launch the ROS bridge server and the tf2 web republisher for the Tactile Robots GUI:
    ```
    ssh -X embedded@192.168.12.77
    mon launch ~/src/gui_relax/launch_relax.launch 
    ```
    3. Launch EtherCAT master :
    ```
    ssh -X embedded@192.168.12.77
    ecat_master 
    ```
    4. Launch xbot2 :
    ```
    ssh -X embedded@192.168.12.77
    xbot2-core --hw ec_imp 
    ```
    5. Launch an auxiliary node to interpolate the joint movements.
    ```
    ssh -X embedded@192.168.12.77
    rosrun utility_plugins jointTrajInterpol 
    ```
- If you want to use the Physical Interaction module to drive the RELAX cobot you need to run the following:
```
ssh -X embedded@192.168.12.77
./src/relax_ws/src/relax_multi_modal/python/relax_interaction_driving.py 
``` 
And enable it through a ROS service from CLI or GUI:

```
rosservice call /enable_physical_interaction 1
```


## Connecting MIR to internet

Now we have wifi connection also for internet with a dongle.
1. Check that pilot pc is connected to MIR wifi but not to MIR ethernet
2. Put someone phone in hotspot mode (in the next future we will use the main router we have)
4. ssh to robot ```ssh -X embedded@192.168.12.77```
3. Check _UUID_ of the phone/router with ```nmcli connection show``` (network manager client)
4. ```sudo nmcli c up uuid <SELECTED UUID>```

**Note** if this is the first time connection, check SSID name with ```sudo nmcli dev wifi list``` and then connect with ```sudo nmcli dev wifi connect --ask <SSID_NAME>```. If things does not work, reboot the system and try with the points above, you should see the new saved connection with ```nmcli connection show```



# Arm usage
Check https://github.com/ADVRHumanoids/iit-relax-ros-pkg/wiki/Relax-startup-with-ROS-and-XBotCore

# Troubleshoot
- Platform does not switch on. Check [cold startup](#cold-startup) section.
- Platform is on but it does not move
  1. Check battery status
  2. Check if you have choose the right mode (manual - autonomous)
  3. Check if some cables are hanging on the platform sides, making the sensors to detect them an not moving to avoid collision

# Other
### old way cabled internet connection (not working anymore for now)
1. On robot, detach the ethernet cable from the com express to the platform (not the one which goes to the arm, which is the Ecat). 
   Attach new ethernet cable from com express to the main lab router (the same of the centauro)
2. Be sure that router is connected to internet
3. From pilot pc be sure to be disconnected to the MIR wifi.
4. From pilot pc connect to the RELAX ethernet configuration (you can use the ethernet card which is normally used for centauro)
5. `embedded@relax-pc.local` and run the `~/connect_internet.sh` script
6. You now should have internet connection for the relax robot
