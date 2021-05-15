# bpyhullgen Usage
To use bpyhullgen launch blender from the command line with the `-P` command line option to execute a python script:

```
blender -P tests/hull_test_7.py
```

In the tests directory there are several unit test scripts that you can look at or modify.

There is a `render_tests.sh` script that will run and render all the unit tests in the tests directory and produce a series of .png image files in the `tests/output` directory. 

If you are able to generate these output images it's probally working correctly.

## User Interface
bpyhullgen has a sidebar panel tab user interface. It may not be visible if an object is not selected. 

![](images/ui/bpyhullgen_ui.png)


## Output

### exportCSV
ExportCSV exports the file hull_export.csv into the current working directory. The following fields are exported for each mesh object in the scene:
- name
- posX
- posY
- posZ
- volume
- face_count
- surface_area
- sizeX
- sizeY
- sizeZ

![Example CSV export](images/csv_export.png)
The output format is comma separated values. 

### ExportPlates
First UV maps selected objects then exports a 2400x2400px bpyhullgen.svg file from the smart projection UV output into the current working directory. 

![](images/bpyhullgen_export_plates.png)

### ExportDXF
This function exports all currently selected objects to DXF format. I created a button to do this so I could consistantly get the same results without having to tweak the options for DXF export. 

One additional thing this function does is apply a default material to any objects that have no material assigned. I found that the DXF exporter would fail if an object has no material assigned so this goes through each object and makes sure at least a default material is assigned if no material exists in the objects material slots which is the default configuration. 

Make sure you have DXF export blender addon enabled or this will fail. The DXF export blender addon is included in the default blender install. 


## Import

### ImportPlates
This function imports the lines exported from the ExportPlates function and cleans them up.

When the plates are exported (.svg file) the geometry contains ALL the inside lines. 

The curves are converted to meshes and all the interior lines are deleted. 

![Import Plates](images/import_plates.png)

The result is much more suitable for laser cutting. The only step needed now is to make sure the scaling is correct. 

### MeasurePoints
Used to measure distance between two points in 3D space. 
1. Select an object
2. Switch to edit mode
3. Make sure you are in Vertex Selection mode
4. Select TWO points (Vertex). 
5. Click MeasurePoints button
The distance in 3D space between the two selected points will be displayed. This function is useful in conjuction with the ScaleTo function when scaling imported plates which were previously exported with the ExportPlates function.
### ScaleTo
Used to rescale all objects to a specific size (desired scale). This is usually used in conjunction with a reference object such as a default plane (2m square) so everything can be scaled to a specific size. When you ExportPlates the size is not preserved (UV mapping limitation). This step is necessary to rescale everything back to the correct size.  

1. Select an object
2. Switch to edit mode
3. Make sure you are in Vertex Selection mode
4. Select TWO points (Vertex). 
5. Click ScaleTo button

The current distance between the two points will be measured and a scale factor will be calculated to determine how to scale ALL objects so the distance between the two selected points is exactly the distance specified in the ScaleTo textbox below the ScaleTo button. 

Blender 2.8x uses Meters for the default unit and most laser cutter software importing DXF files use mm for default unit. After you determine the correct scale - scaling everything by 1000 works great. 

## Scene
### DeleteAll
Utility function to delete all objects in scene except Lights, Camera, and Empties. I found this function useful to start from scratch with procedurally generating objects from a script without having to select all, then unselect camera, light, and empties sometimes I use to track to a focus point before doing delete.
### GenScene
Generates a background backdrop with curved corner for rendering. Utility function I created when deleting all objects and procedurally adding new ones objects and I wanted a backdrop quickly. 

## Modify
### Solidify Selection
Applies a solidify modifier with thickness -0.03 (outside) to all selected objects. This is useful for quickly adding a thickness for rendering when you have many procedurally generated objects and don't want to add the modifier to each one. 
### SeparateMat
Separates an object by materials and renames each separated object to a useful name. Used in conjuction with ApplyAllBool which creates a useful name for each material based on the boolean cutter object which is cutting the base object. The renaming allows the resulting plates to inherit the name of the chine definition object which defined the boolean cut which makes everything more organized.
### ApplyAllBool
Iterates through all objects in scene and applies boolean modifiers in the modifier stack. A unique material with color value based on the hash value for each object name is genrated and assigned to each face affected by each individual boolean modifier. Additional material slots will be created if necessary. 
![Bool Applied auto gen colors](images/bool_applied_unique_colors.png)

### BendStress
This feature is for analyzing the amount of bend stress on various parts of a plate. The angles between each face on selected objects (supports multiple selections) is measured and a color assigned to vertex group in relation to the bend angle between the faces. Blender internally has a "Mesh Analysis" feature that can be set to "Sharp" which will show the sharpness of edges but this only works in edit mode and only with objects that have thickness. Plates with no thickness don't seem to work. Also with the blender internal "Mesh Analysis - Sharp" you need to manualy adjust the angle to "tune" it to the object you are trying to analyse with the min and max angle parameter. The bendstress feature of bpyhullgen bakes the angle ratios into the vertex color of each object so you can render it later and view bend stress on multiple objects at once. It also automatically calculates the min and max angles for all faces in the object so you can get maximum contrast visualization without having to tweak it. If the resolution of the curve on the plate is high resolution the angle between each face may be less than 1 degree (0.3 degrees or something like that) and it takes time to tune manually. 

This function would be more useful if it displayed hard value calibrated bend values such as bend amount per Centimeter or bend amount per Meter. This enhancement could easily be added to what is here here now already as a foundation. Getting the code to procedurally measure face angles and assign bend angle derived vertex colors to a renderable material was the first step. 

![](images/2020_tenth/2021_01_16_133807_016.jpg)
When building smaller aluminum scale models I had to really push hard on the ends and I ended up building a jig to hold the bends in place prior to welding. I couldn't bend it by hand, it needed to be tortured. I remember thinking to myself next time I will find a way to analyze the bend amount so I know what I'm up against and where the critical bends are. That's how this function started. 

You can see in this example BendStress plate analysis the tips of the side plates are the most bend in the whole design. 
![PreLaserClean Options](images/bend_stress_output.png)

### PreLaserClean
When defining structural members they need to be solid objects to correctly create the cutouts in other structural members. When fabricating you need to flatten each object so it's a 2D representation. Plates are cleaned up by deleting faces that are not aligned to a specific normal. For example keel plates are cleaned by deleting all faces that are not facing to the left side. Bulkheads are cleaned by deleting all faces not facing forward.
![PreLaserClean Options](images/prelaserclean_options.png)
The following options are available to clean specific directions, Front, Left, Up, Down.

The Auto option follows the following logic based on object name:
- Keel.* = Left
- Bulkhead. = Front
- cutterchine. = up

This function only operates on currently selected objects. 
### Cut Windows
Windows are created procedurally but no cuts for the windows are created in the hull until you call this function. This allows you to preserve the hull shape as a watertight mesh for other modeling purposes. This function calculates which hull plates intersect which windows and only adds boolean difference modifiers to cut the window hole to the hull places that actually intersect the window mesh object. 
### AL Plates
Procedurally creates an Aluminum looking material and assigns it to all Bulkheads, chines, keels, and support structures. When many objects are created procedurally it takes a long time to change material for all of them and this does it quickly.
### InShrink
This function is currently under development so not documented yet. 
### OLShrink
Collapses all branches in the outliner hierarchy view. When lots of objects are created procedurally it gets really messy in the outliner. I couldn't find a way to do this through code before the window is displayed because the context was not correct so I added a button to do it manually. 

## Common Errors
If boolean modifiers are not applied sometimes results are not as expected. 

Suggest run the ApplyAllBool operator 