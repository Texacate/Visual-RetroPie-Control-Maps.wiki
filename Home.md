
# Project Goal
Displaying a visual map or legend of how the hardware control are mapped, on a RetroPie cabinet

# Introduction 

The inspiration for this project came out of a desire to improve the user friendliness of my RetroPie arcade cabinet.  

If you are new to RetrioPie or just want to get started setting up a retro gaming console system, I would encourage anyone to visit http://retropie.org.uk/   It is and excellent resource.   

This project is more advanced, and is not for intended someone brand new to RertoPie and MAME cabinets.  It is intended for someone who has a experience with RetroPie, EmulationStation, RetroArch, SSH, and the linux shell.  If you are building you own standup, multi-player, multi-system gaming cabinet based on RetroPie, then I hope you find this helpful.

Note: This is still a work in progress, but I do have a prototype working. Please send any feedback to <email_addr>.  


# Background

My cabinet is a two player system, with 1 joystick and 6 action buttons per player, a track-ball in the center, and pinball buttons on the sides.  This heart of my system a Raspberry Pi 3B.

As you know, virtually every original arcade cabinet had a unique control layout, with different numbers of buttons. MAME cabinets are already a design compromise with many button going used in many games.   My first step towards user friendliness of my cabinet was to illuminate only the buttons that are active in any given game. I purchased LED buttons, and a 16 channel LED driver from Ultimark. The software to drive the button LED is called called Poor-man's LEDBlinky with RetroPie and Pac-Drive.  I recommend doing this as a first step before tackling a project like the one I’m describing.

Next, I wanted to have a way to remind myself “what buttons cause what action”, in any given arcade game. For console games, remembering what the buttons do is less of a problem. The original consoles systems had fewer buttons on the controller, and there is only one button layout to deal with.

Solving this problem for arcade games on my multi-game cabinet was the main inspiration of this project, and after posting on the RetroPie forums, I was forwarded to an earlier thread with more-or-less the same objective.
https://retropie.org.uk/forum/topic/21464/show-control-panel-layout-before-game-starts-in-retropie-just-like-arcade1up-does
This thread has lots of great idea on how to generate and display the button mapping.    

# PROBLEMS

There’s lots of little problems and decision that need to be made when crafting a solution.  In general, you have to decide:

## What controls do you want to display
* Just the buttons ?
* Joysticks too ?
* Trackballs and spinners ?
## Where to display the control map
* Somewhere on a main display screen?
* On a separate screen ?
## When to display the control map
* Persistently so it is visible during game play?
* On-Demand?
* Temporarily, at the beginning of game play ?
## Where to get the control mapping information?
* What format it it in ?
* Since the is not such thing a s a standard MAME cabinet layout, what is available to generate control mapping diagrams that match MY cabinet layout?

# The W’s influence the all How-To decisions.

## My personal requirements 
* I was only concerned with labeling the button actions.
* I wanted the map to be persistent.  When the game was active, I wanted to be a to glance at the control map, and ignore it when I don’t need it.
* I did not want a “transparent” map to obscure the main game area. 
You have have different requirements, and a different solution much suit you better.  

## Therefore
* If I am to display a persistent button map on the main screen, and I don’t want to obscure the game play area, then the overlay is the only place to do it. 
* Alternatively, if I use a second, much smaller LED screen to display the ButtonMap, it can be located somewhere else, ask would not impact ant of the existing setup or overlay art.  Some of the overlays I have collected are very beautiful, designed by much more talked artists than I will ever be. It would be a shame to cover up a portion of them.


# Hardware

My hardware setup consists of two Raspberry Pi devices, each with their own display.  The main RPi runs RetroPie, and drives the large HDMI TV display in my cabinet.  The buttonMap display is a 5” LCD display driven by a second RPi.  It’s located under the large HDMI monitor, close to my Player1 controls.   Down the road, I might extent the project to have two button map displays, one for each player.

<insert picture of final setup>

<insert closeup of button map>

Initially I thought I could use a single RPi, and have game running on the HDMI port and have a static image on the LCD port.   However Raspian only has one frame buffer.  You can drive the HDMI port, or the LCD port, but not both at the time.  There are workarounds, but they were beyond my experience. This limtiation is how I arrived at using a second RPi for the button map.


# Software Summary 

The software consist of three main components
1. Something to generate a set button map
1. RPi1 must tell RPi2 what game is plying, and
1. RPi2 must display the appropriate button map.

## Generating a per-game button map that matches the layout of my cabinet’s controls
(describe the graphic generation process) 

## Pi-to-Pi communication
(desribe the python client/server, and instruction set)

## Display the selected button map
(describe the image hierarchy, selection rules)

# Installing the software components 
(describe how to obtain my python client/server scripts)
(how install get FIB)
(how to set up a daemon on RPi2 to auto-run the server)

# Testing and Configuring the software
(testing tips)
