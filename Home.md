# Project Goal
Displaying a visual diagram (or legend) of how the in-game actions of the **currently selected game** are mapped to the hardware controls (buttons, joysticks, trackballs, spinners, etc).

# Table of Contents
[Introduction](https://github.com/Texacate/Visual-RetroPie-Control-Maps/wiki#design-decisions)  
[Background](https://github.com/Texacate/Visual-RetroPie-Control-Maps/wiki#background)  
[Design Decisions](https://github.com/Texacate/Visual-RetroPie-Control-Maps/wiki#design-decisions)  
[Hardware Summary](https://github.com/Texacate/Visual-RetroPie-Control-Maps/wiki#hardware-summary)  
[Software Summary](https://github.com/Texacate/Visual-RetroPie-Control-Maps/wiki#software-summary)  
[Installing the software components](https://github.com/Texacate/Visual-RetroPie-Control-Maps/wiki#installing-the-software-components)  
[Testing and configuration](https://github.com/Texacate/Visual-RetroPie-Control-Maps/wiki#testing-and-configuration)  

# Introduction 
The inspiration for this project came out of a desire to improve the user friendliness of my RetroPie arcade cabinet.  

If you want to get started in retro gaming and are new to RetrioPie, I would encourage anyone to visit http://retropie.org.uk  It is an excellent resource.   

This project is more advanced, and is not for intended someone new to RetroPie and MAME cabinets.  It assumes some basic knowledge of RetroPie, EmulationStation, RetroArch, SSH, and the linux shell.  But, if you're building you own multi-player, multi-system gaming cabinet based on RetroPie, then I hope you find this helpful.

Note: This is still a work in progress, but I do have a prototype working.

# Background

My cabinet is a two player system, with 1 joystick and 6 action buttons per player, a track-ball in the center, and pinball buttons on the sides.  At the heart of my system is a Raspberry Pi 3B.

As you know, virtually every original arcade cabinet had a unique control layout, with different numbers of buttons. MAME cabinets are already a design compromise with buttons going used in many games.   My first step to improve  user friendliness was to illuminate only the buttons that are active in any given game. I installed LED buttons, and a 16 channel LED driver from [Ultimarc](http://www.ultimarc.com). The software to drive the button LEDs is found here [Poor-man's LEDBlinky with RetroPie and Pac-Drive](https://gist.github.com/savetheclocktower/c7644597c9c4c3990b7fee363d5f03c1).  I recommend doing this as a first step before tackling a project like this.

Next, I wanted an easy way to remind myself **_what buttons cause what action_**, in any given arcade game. For console games, remembering the button functionality is less of an issue. The original consoles systems have fewer buttons, and one controller layout to deal with.  However the project will easily display console diagrams too.

Solving this problem for arcade games on multi-game cabinets was the main inspiration of this project. After posting on the RetroPie forums, I was forwarded to an earlier thread with more-or-less the same objective.
https://retropie.org.uk/forum/topic/21464/show-control-panel-layout-before-game-starts-in-retropie-just-like-arcade1up-does
This thread has lots of great ideas on how to generate and display the button mapping.    

# Design Decisions
There are many decisions that need to be made when crafting a solution.  In general, you have to choose:

### Which controls to display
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
Your requirements might be different, and there's many different ways to solve a problem.  This is just one such way.

* I was concerned mostly with labeling the button actions.
* I wanted the map to be persistent, yet non-intrusive.  When the game is active, I want to be able to glance at the control map, and ignore it when I don’t need it.
* I did not want a “transparent” map to obscure the main game area. 

## Display Options
* In order to display a persistent button map **on the main screen**, and not obscure the game play area, the RetroArch overlay is the only place. While RetroArch can display some generic controls over the game video, I didn't find it useful. And RetroArch does not support multiple layers in overlay/bezel area of the screen.
* Alternatively, a second, much smaller dedicated LCD screen could be used to display the button map. It would not impact the existing setup or overlay art.  Some of the overlays I have collected are very beautiful, designed by much more talented artists than I will ever be. I felt it would be a shame to cover up a portion of their artwork.  This is the route I chose.

Note: Although this project is intended to display control-map diagrams, it could easily be altered to display a dynamic marquee, box art, flyers, or any number of things.  The software doesn't much care what image it's displaying. 

# Hardware Summary
My hardware setup consists of two Raspberry Pi devices, each with their own display.  The main rRaspberry Pi (RPi1) runs RetroPie, and drives a 28" HDMI display in my cabinet.  The buttonMap display is a 5” LCD display driven by a second Raspberry Pi (RPi2).  It’s located under the large HDMI monitor, close to my Player1 controls.   Down the road, I might extend the project to include multiple button map displays, one for each player.

(insert picture of final setup)

(insert closeup of button map)



# Software Summary 

The software consist of three main components
1. Something to generate a set of button map images
1. RPi1 must tell RPi2 what game is playing, and
1. RPi2 must display the appropriate button map.

Initially I thought I could use a single RPi, and have the game run via the HDMI port and also have a static image displayed on the LCD port.   However Raspian only has one frame buffer.  You can drive the HDMI port, or the LCD port, but not both at the same time. This limtiation is how I arrived at using a second RPi for the button map.

## 1) Generating a per-game button map that matches the layout of my cabinet’s controls
(describe the graphic generation process) 

## 2) Pi-to-Pi communication

Communication between the two RPi's is done by establishing a TCPIP socket between the two computers.  Instructions are sent by a client running the main raspberry pi (RPi1) to a server running on the second raspberry pi (RPi2).  The server listens for socket connections, interprets the instructions, takes some action, and sends an acknowledge message back to the client.  Note all communication is initiated by the client.  The server only responds to the message, and takes some action. 

The client is a Python script named: `simpleClinet.py`, which runs on RPi1  
The server is a Python script named: `simpleServer.py`, which runs on RPi2

I use python3, however I believe the scripts also work with python2.7  

### Valid client instructions
* **"GET"** - Used for testing. The sever will send a response back the the client "Yo, What's up".
* **"REPEAT some string of text"** - Used for testing.  The server will strip the keyword REPEAT, and echo the string that was sent.
* **"PATH subdirectory rom_basename"** - Used for testing. Returns the full pathname of the image file residing on the server.  Note this command does not display the image.
* **"OPEN subdirectory rom_basename"** - This command instructs the server on RPi2 to display the image file returned by the PATH keyword.
* **"CLOSE"** - This command instucts the server to kill the linux process that is currently displaying an image, but leave the server running.
* **"KILL"** - Instruct the server process to terminate. 

## 3) Display the corresponding button map

### Image hierarchy
Emulation Station establishes an organized directory hierarchy for storing and accessing rom files. This project follows a similar directory structure for storing the control-map diagrams.  

Namely: **button map_root_directory** / **subdirectory** / **rom_basename**+**image_suffix**

For Example: The rom being selected by EmulationStation on RPi1:   
`/home/pi/RetroPie/roms/arcade/pacman.zip`  
Corresponds to the control diagram image on RPi2:  
`/home/pi/button_map/arcade/pacman.png`  

* The default **button map_root_directory** is `/home/pi/button_map`.  If a different directory is desired, edit the `image_dir` variable near the top of the `simpleServer.py` file.
* The **subdirectory** will be determined by EmulationStation.  ES passes the system directory name to the `run_command-onstart.sh` script. The the subdirectory name is passed to client and finally to the server.  Note: You must use the same directory structure on the server/RPi2 for images, as the client/RPi1 uses for roms, else the desired image won't be found.
* The **rom_basename** is handled similarly to the subdirectory. ES passes the rom file name to `run_command-onstart.sh` where the suffix (.zip, .7x, etc.) is stripped off, leaving only the basename of the rom. The rom's basename is passed to client and finally to the server.  Note: The image file on the server must have the exact same basename as the rom, else the desired image won't be found.
* The default **image_suffix** is `.png`.  However the user can change this by editing the `image_type` variable near the top of the `simpleServer.py` script. Other common extensions might be: `.jpg`, or `-image.jpg`

### Image selection rules

If the corresponding image file is not found, the server program will look for alternative images to use.  Here are the search rules:  

* If the rom-specific image is not found, look file an image file with the basename "default", inside the same subdirectory.  Example: `/home/pi/button_map/arcade/default.png`  This is convenient for console systems like Nintendo, Sega Genesis, etc. or the MAME defaults.
* If the system default image is not found, look file an image file with the basename "default", inside the "button map_root_directory" folder.  Example: `/home/pi/button_map/default.png`  This is convenient for the generic RetroArch button names: A, B, X, Y, L, R etc.
* If that file is not found, I have selected a generic image that should be on everyone's raspberry pi.
* If none of the above is found, send a garbage string.  Currently, this crashes the server process.  I could use suggestion on how to make how to make this more stable.

Finally: Upon the ending a game, the client instructs the server to display the EmulationStation button mapping.  The file must reside in the "all" subdirectory, and have a basename of "emulation_station".  For Example: `/home/pi/button_map/all/emulation_station.png`

# Installing the software components

(describe how to obtain my python client/server scripts)

(how install get FBI)

(how to set up a daemon on RPi2 to auto-run the server)

# Testing and configuration

(testing tips)