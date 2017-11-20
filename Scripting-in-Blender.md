Blender uses python as its scripting language, so make sure you can deal with it before pouring time into reading this.

## Ways you can Interact with Things in Blender

Two ways. You can edit Blender's data model directly, or you can call global commands which are dependent on what's happening within the GUI of blender.

Getting objects from within the data model are done as shown:
```
cam = bpy.data.objects["Camera"]
```
These have all the properties associated with them that you can see on the properties editor, like materials and constraint and stuff.

The global commands are like the equivalent of pressing buttons within the GUI, and are formatted like this:
```
bpy.ops.object.constraint_add(type='TRACK_TO')
tracker = bpy.context.object.constraints["Track To"]
tracker.name = "Lassie"
tracker.target = "Timmy"
```
You'll notice that these commands don't have an object specified within them, it just refers to some abstract object. That's because the object is determined by what the user has currently selected.

`object` always refers to the active object (same with its alias, `active_object`), of which there can only be one. This is equivalent to whatever is selected in the 'outliner' editor type (that's the top bit of the right sidebar in default view, where it lists all the entities present in the scene). You can assign objects from the data model to be the active object using the following:
```
bpy.context.scene.objects.active = bpy.data.objects["Camera"]
```

The alternatives is using `selected_objects`, which is a list containing all the selected objects in the third person view. You can assign them like so:
```
bpy.data.objects['Camera'].select = True
```

However, we're probably going to stick with using the data model to interact with blender. Its absolute nature makes it easier to follow compared to the complex context of blender's GUI. This means that the data model is usually quite a few lines of code shorter than the GUI counterpart.


## Figuring out how to do stuff or: What? Then why did you tell me all that?

Knowing the interaction between Blender's data model and its control model is key to figuring out how to do stuff with Blender's scripting API. Googling is pretty much impossible in terms of the scripting interface, all you get is tutorials on how to do it in program.

Choose Blender's 'Scripting' layout (If you've never seen a Blender before, It's a dropdown menu at the top of the screen with some boxes and the word 'Default' next to it). You should have 4 main windows:
  * The bottom one is a python, with the blender module pre-loaded
  * console the left one is a text editor 
    * Also note the 'run script' button and the 'templates' menu at the bottom of it
    * You have to manually import the bpy module yourself
  * the right one is the standard 3D view
  * the top one is a log

You can probably figure out the ins and outs yourself, but I want to draw your attention to the log. Any time your press any button on the interface, Blender spits out the appropriate python command there. Using this, you can Google for the task you are trying to accomplish, follow through a GUI tutorial, and note down the commands that appear in the log whenever you click a button. To copy the commands from the log, right click so it is highlighted and press Ctrl-C (or equivalent). After you do this, make sure you clear the selected lines by pressing 'a', or by right-clicking them.

Quite frequently, these commands interact with the control side of the program, and thus will need to convert them into their data model equivalents. Hopefully you'll be able to do this using the guide above.

For instance, the command that's given when creating a tracking constraint is `bpy.ops.object.constraint_add(type="TRACK_TO")`, and its data model equivalent is `bpy.data.objects["Camera"].constraints.new("TRACK_TO")`. It was just a matter of finding the object's corresponding attribute. The weird constructor thingo used the same parameters as the data model's format.

Adding new objects is generally done using:
```
object = bpy.data.objects.new("type", extra_data)
bpy.context.scene.objects.link(object) # add the object into the scene
```
If you don't have any extra data, put `None` there instead.

Still, you'll probably find yourself using `dir(blenderObject)` quite frequently to figure out what methods are available to use.