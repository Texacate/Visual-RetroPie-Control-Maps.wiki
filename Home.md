# Project Goal
Displaying a visual diagram (or legend) of how the hardware controls (buttons, joysticks, trackballs, spinners, etc) are mapped to the **specific** in-game actions of the **currently selected game**.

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
Your requirements might be different, and there are many different ways to solve a problem.  This is just one such way.

* I was concerned mostly with labeling the button actions.
* I wanted the map to be persistent, yet non-intrusive.  When the game is active, I want to be able to glance at the control map, and ignore it when I don’t need it.
* I did not want a “transparent” map to obscure the main game area. 

## Display Options
* In order to display a persistent button map **on the main screen**, and not obscure the game play area, the RetroArch overlay is the only place to do it. While RetroArch can display some generic controls over the game video, I didn't find it useful. And RetroArch does not support multiple layers in overlay/bezel area of the screen.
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

Communication between the two RPi's is done by establishing a TCPIP socket between the two computers.  Instructions are sent from main raspberry pi (RPi1) to a server running on the second raspberry pi. (RPi2).  The RPi2 server listens for socket connections, interprets the instructions, take some action, and send an acknowledge message back then client on RPi1.  Note all communication is initiated by the client.  The server only responds to the message, and takes some action. 

### Valid client instructions
* "GET"  - which I use for testing. The sever will send a response back the the client "Yo, What's up".
* "REPEAT some string of text" - Used for testing.  The server will strip the keyword REPEAT, and echo the string that was sent
* "KILL"- will tell the server process to terminate. 
* "PATH system_name rom_basename" - Used for testing. Returns the full pathname of the image file residing on the server.  Note this command does not display the image.
* "OPEN system_name rom_basename" - This command instructs the server on RPi2 to display the image file returned by the PATH command.
* "CLOSE" - This command instucts the server to kill the linux process that is currently displaying an image, but leave the server running.

## Display the corresponding button map

### Image hierarchy
Emulation Station establishes a organized directory hierarchy for storing and accessing rom files.  RetroArch also follows an identical directory structure for all overlay files. This project follows a similar directory structure for storing the control-map diagrams.  
Namely: **button map_root_directory** / **system_name** / **rom_basename**+**image_suffix**

For Example on RPi2:  
`/home/pi/button_map/arcade/pacman.png`  
`/home/pi/button_map/neogeo/sf2.png`  
Corresponds the rom being selected in EmulationStation on RPi1:   
`/home/pi/RetroPie/roms/arcade/pacman.zip`  
`/home/pi/RetroPie/neogeo/sf2.zip`  

* The default for the **button map_root_directory** is `/home/pi/button_map`, but the user can change this by editing the `image_dir` variable near the top of the `simpleServer.py` file.
* The default for the **system_name** will be determined by arguments passed to the run_command-onstart.sh EmulationStation. You must use the same directory structure on the server/RPi2 for images, as the client/RPi1 uses for roms, else the desired image won't be found.
* The **rom_basename** will be determined by by EmulationStation. It is passed to the run_command-onstart.sh, echo intern call the client program.  Note: I strip off the suffix (.zip, .7x, etc.) inside the run_command-onstart.sh scripts before passing the basename of the rom file to the client program.  The image file on the server must have the exact same basename as the rom, else the desired image won't be found.
* The default **image_suffix** for the image file is `.png`.  However the user can change this by editing the `image_type` variable near the top of the `simpleServer.py` file. Typical extensions might be: `.jpg`, or `-image.jpg`

### Image section rules

If the corresponding image file is not found, the server program will look for alternative images.  Here are the search rules:  

* If the rom-specific image is not found, look file an image file with the basename "default", inside the "system_name" folder.  Example: `/home/pi/button_map/arcade/default.png`  This is convenient for system defaults you have defined in your `/opt/retropie/configs/retroarch/(system_name)/retroarch.cfg` file.
* If the system default image is not found, look file an image file with the basename "default", inside the "button map_root_directory" folder.  Example: `/home/pi/button_map/default.png`  This is convenient for the overall RetroArch button names: A, B, X, Y, L2, L3 etc.
* If that file is not found, I have elected a generic image that should be on everyones raspberry pi.
* If none of the above is found, send a garbage string.  Currently, this crashes the server process.  I could use suggestion on how to make how to make this more stable.

Finally: Upon the ending a game, the client instructs the server to display image for the EmulationStation button map.  The file must reside in the "all" directory, and have a basename of "emulation_station".  For Example: `/home/pi/button_map/all/emulation_station.png`


# Installing the software components

(describe how to obtain my python client/server scripts)

(how install get FBI)

(how to set up a daemon on RPi2 to auto-run the server)

# Testing and configuring the software

(testing tips)