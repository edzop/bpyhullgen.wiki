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


## Measure
### SelectedFaces
Measures the selected faces of the current object. The number of selected faces and total surface area of selected faces for current object will be displayed in the status bar.
### AllFaces
Measures all the faces of the current object. The total number of faces and total surface area of all faces will be displayed in the status bar. 
### MeasureVolume
The volume for the currently selected object will be displayed in the status bar. Only the first object is calculated if multiple selections exist. 
### Calc CG
Calculates the center of mass for multiple objects. A new empty named "CG" will be created in the scene and placed where the center of gravity exists. Multiple object selections are allowed. 

## Hydrostatics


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

The option to choose an alternate filename is not currently implemented. 

### ExportPlates
First UV maps selected objects then exports a 2400x2400px bpyhullgen.svg file from the smart projection UV output into the current working directory. The option to choose an alternate filename is not currently implemented. 

![](images/bpyhullgen_export_plates.png)



## Import

### ImportPlates
### MeasurePoints
### ScaleTo

## Scene
### DeleteAll
### GenScene


## Modify
### Solidify Selection
Applies a solidify modifier with thickness -0.03 (outside) to all selected objects. This is useful for quickly adding a thickness for rendering when you have many procedurally generated objects and don't want to add the modifier to each one. 
### SeparateMat
Separates an object by materials and renames each separated object to a useful name. Used in conjuction with ApplyAllBool which creates a useful name for each material based on the boolean cutter object which is cutting the base object. The renaming allows the resulting plates to inherit the name of the chine definition object which defined the boolean cut which makes everything more organized.
### ApplyAllBool
Iterates through all objects in scene and applies boolean modifiers in the modifier stack. A unique material with color value based on the hash value for each object name is genrated and assigned to each face affected by each individual boolean modifier. Additional material slots will be created if necessary. 
![Bool Applied auto gen colors](images/bool_applied_unique_colors.png)
### PreLaserClean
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