# Relax usage notes
*As now these are just notes, they have to be checked, including grammar issues*

Official MIR documentation is [here](https://supportportal.mobile-industrial-robots.com/support-files/manuals/html/en/mir250_user_guide_1.4/content/_resources/pdf/mir250%20user%20guide%201.4_en.pdf).   
In the official doc there are photos and better explanations, so refers there first. This wiki is just a recap for fast remembering.

## Switch on the platform
Switch buttons for the platform are in the bottom left part.  
1. To switch on, press the power button (the right one among the three)  

**Note**
If it does not switch on, see *cold startup* section

2. Choose your mode by rotating the key (**manual** - right or **autonomous** - left)

3. Connect your pc to the MIR wifi (`MiR_202303115` - password is `D3A5L9h8G9yIpsTl`)

4. Visit the web GUI at [http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00](http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00)  
  if links does not work, check the ip address of the link itself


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
1. Remove the platform back cover. There are two "mechanical" button to push to remove it without breaking anything. Do not pull without pressing the buttons
2. There is a gold pommel to rotate. Rotate it clockwise
3. Pull down the lever, such that the connector will detach

## Recharge the battery
When you finish your experiment, please check the battery status. If it is low, it is nice to connect it to the charger for next person that it will use it.  
1. The power supply is in the not locked wardrobe at the end of the room. Be sure to take the MIR one (it has a handle on the top) and not the Centauro one (which has a label _centauro_ on it).
2. Remove the back cover. Localize the plug on the right part
3. Is it ok to keep the battery connected to the robot while charging (**todo** it _should_ remain connected or it is not important?)  
4. **todo** check for other setup on the power supply or some other safety rules, or other things I forgot to mention

## Manual Mode
_todo_
1. Connect to the robot through the web gui. 
2. Select manual mode. Gui remembers you the restart button must be pressed.
3. The restart button is on the yellow emergency case put on the platform should blink blue. Press it. (so it **is not** one of the three buttons in the bottom left part of the robot
4. Enjoy!



## Autonomous Mode
_todo_

## Web Gui Info
_todo_ 

gui is at [http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00](http://192.168.12.20/dashboards/mirconst-guid-0000-0001-dashboards00)

## Connecting MIR to internet
_todo_