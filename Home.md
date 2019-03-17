# Project Goal
Displaying a visual map or legend of how the hardware control are mapped to in-game actions, on a RetroPie cabinet

# Introduction 

The inspiration for this project came out of a desire to improve the user friendliness of my RetroPie arcade cabinet.  

If you want to get started in retro gaming and are new to RetrioPie, I would encourage anyone to visit http://retropie.org.uk  It is an excellent resource.   

This project is more advanced, and is not for intended someone new to RetroPie and MAME cabinets.  It assumes some basic knowledge of RetroPie, EmulationStation, RetroArch, SSH, and the linux shell.  But, if you're building you own multi-player, multi-system gaming cabinet based on RetroPie, then I hope you find this helpful.

Note: This is still a work in progress, but I do have a prototype working. Please send any feedback to <email_addr>.  


# Background

My cabinet is a two player system, with 1 joystick and 6 action buttons per player, a track-ball in the center, and pinball buttons on the sides.  At the heart of my system is a Raspberry Pi 3B.

As you know, virtually every original arcade cabinet had a unique control layout, with different numbers of buttons. MAME cabinets are already a design compromise with buttons going used in many games.   My first step to improve  user friendliness was to illuminate only the buttons that are active in any given game. I installed LED buttons, and a 16 channel LED driver from [Ultimarc](http://www.ultimarc.com). The software to drive the button LEDs is found here [Poor-man's LEDBlinky with RetroPie and Pac-Drive](https://gist.github.com/savetheclocktower/c7644597c9c4c3990b7fee363d5f03c1).  I recommend doing this as a first step before tackling a project like this.

Next, I wanted an easy way to remind myself **_what buttons cause what action_**, in any given arcade game. For console games, remembering the button functionality is less of an issue. The original consoles systems had fewer buttons, and there is only one controller layout to deal with.

Solving this problem for arcade games on multi-game cabinets was the main inspiration of this project. After posting on the RetroPie forums, I was forwarded to an earlier thread with more-or-less the same objective.
https://retropie.org.uk/forum/topic/21464/show-control-panel-layout-before-game-starts-in-retropie-just-like-arcade1up-does
This thread has lots of great ideas on how to generate and display the button mapping.    

# Design Decisions
There are many decisions that need to be made when crafting a solution.  In general, you have to choose:

### What controls do you want to display
* Just the buttons?
* Joysticks too?
* Trackballs and spinners?
### Where to display the control map
* Somewhere on a main display screen?
* On a separate screen?
### When to display the control map
* Persistently, so it is always visible during game play?
* Visible On-Demand?
* Temporarily, at the beginning of game play ?
### Where to get the control mapping information
* What format is it in?
* Since the is no such thing as a standard MAME cabinet layout, what tools are available to generate custom diagrams that match a specific cabinet's control layout?

# The W’s influence the all HowTo decisions.

## My personal requirements 
Your requirements might be different, and would lead to different type of solution. Also, there are many different ways to solve a problem.  This is just one such way.

* I was concerned mostly with labeling the button actions.
* I wanted the map to be persistent, yet non-intrusive.  When the game is active, I want to be able to glance at the control map, and ignore it when I don’t need it.
* I did not want a “transparent” map to obscure the main game area. 

## Display Options
* In order to display a persistent button map **on the main screen**, and not obscure the game play area, the RetroArch overlay is the only place to do it.  RetroArch does not support layers of overlay art. 
* Alternatively, a second, much smaller LCD screen could be used to display the button map. It would not impact the existing setup or overlay art.  Some of the overlays I have collected are very beautiful, designed by much more talented artists than I will ever be. I felt it would be a shame to cover up a portion of their artwork.

# Hardware

My hardware setup consists of two Raspberry Pi devices, each with their own display.  The main RPi runs RetroPie, and drives the large HDMI display in my cabinet.  The buttonMap display is a 5” LCD display driven by a second RPi.  It’s located under the large HDMI monitor, close to my Player1 controls.   Down the road, I might extend the project to include two button map displays, one for each player.

(insert picture of final setup)

(insert closeup of button map)

Initially I thought I could use a single RPi, and have the game run via the HDMI port and also have a static image displayed on the LCD port.   However Raspian only has one frame buffer.  You can drive the HDMI port, or the LCD port, but not both at the same time.  There are workarounds, but they were beyond my experience level. This limtiation is how I arrived at using a second RPi for the button map.

# Software Summary 

The software consist of three main components
1. Something to generate a set of button map images
1. RPi1 must tell RPi2 what game is playing, and
1. RPi2 must display the appropriate button map.

## Generating a per-game button map that matches the layout of my cabinet’s controls
(describe the graphic generation process) 

## Pi-to-Pi communication

(desribe the python client/server, and instruction set)

## Display the corresponding button map
(describe the image hierarchy, selection rules)

# Installing the software components
 
(describe how to obtain my python client/server scripts)

(how install get FBI)

(how to set up a daemon on RPi2 to auto-run the server)

# Testing and configuring the software

(testing tips)