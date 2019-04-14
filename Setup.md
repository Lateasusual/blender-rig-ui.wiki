# Creating a custom UI

![](https://i.imgur.com/GlUGl9x.png)

Canvas: Collection of mesh objects to draw as the UI

Text Target: Text-Block to write layout data to

Offset Object: Defines Rotation and Position of layout (if it's a plane, then imagine it as the background for the layout. A 2x2 Plane represents 200x200 pixels, centred on the origin)

Build UI: Writes UI data to the specified text block 

New UI canvas: Just makes a blank textblock and collection (default names are "Collection" and "RIGUI_Layout")


Rig: Armature data to grab linkable bones from

Bone: Bone to link button object to (selecting this in the UI will select that bone in the rig)

Color: Border color for your button (In viewport shading -> Color set as Object to preview colors in the layout)


# Using custom UI

If you select a rig the Button settings will change to rig settings:

![](https://i.imgur.com/ivJuJKB.png)

UI: Text object to load the custom UI for this rig from

Open a new Image Editor window:

![](https://i.imgur.com/cm3RoWi.png)

Pressing the button on the left of the header will activate the UI. It will show as blank if the active object doesn't have a UI associated with it. If you select a rig with a UI and enter pose mode the UI will load.
