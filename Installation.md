#bpyhullgen Installation

## Requirements
- bpyhullgen uses [Blender](https://www.blender.org/) (version 2.8 or later) to generate the mesh geometry.

Under the hood bpyhullgen uses [Blender Python API](https://docs.blender.org/api/current/index.html) 

Blender is usually bundled with it's own version of python so no additional dependencies are needed. At the time of this writing blender was bundled with Python 3.7

bpyhullgen has been tested on Linux. I have not tried it on other platforms yet. 


## Installation
I currently have the bpyhullgen folder linked to my installation blender/2.8x/scripts/addons/ folder.

Once it's copied to this folder you need to goto blender menu Edit -> Preferences -> Addons and enable the addon. 

It's possible to package it up into a .zip file for auto installation but I haven't researched how to do this. 
