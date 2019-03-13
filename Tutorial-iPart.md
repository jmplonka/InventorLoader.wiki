# Motivation
Let's think about something like constructing a set of perforated plates with an eyelet.
Each part with a different number fo punched holes in x and y direction and different eyelet diameters.
![Tutorial-iPart_A](https://user-images.githubusercontent.com/25669562/54303912-57c5d400-45c4-11e9-9ef3-5c6cda4b73db.png)
# Options
* You can now create a part for each desired dimaeter number of holes and eyelet Diameter - could be time-consuming.
* Or much easyer: define a eyelet-plate and set up all parameters and their relation, define the parameters
for each variant. And - if necessary, define simply a new variant be appending a new set. Don't worry
creating Part-Variants will do the most of the work for you automatically.

# Technical information
Part-Variations, or simply iPart, allows you to vary the dimensions of your construction (e.g. the eyelet-plate) by a dedicated set of parameters (e.g. the eyelet-diameter distance between the holes, raft-Dimension and eyelet diameter).

In principle you need two tables:
* The first table holds all used parameters (fixed and hinged). The value of the parameter can be used inside your construction by using formulas instead of the raw value.
* The second table consists of a unique name for your part variation an a defined set of parameters. 

First of all: switch to worbnech "Inventor":
![Tutorial-iPart_C](https://user-images.githubusercontent.com/25669562/54304558-b770af00-45c5-11e9-8040-c0e29916e67c.png)

Let's start with our construction ([download 1st-step-costruction](../raw/master/Examples/Tutorial-iPart.Step01.FCStd)). Therefore we need a 2D-Sketchfor the shape of our plate with the eyelet (Menu: Inventor->Create Sketch->2D-Sketch [I, 2]) and select XY-Plane a the sketch's base orientation (no Offset and no reverse direction needed):

![Tutorial-iPart_B](https://user-images.githubusercontent.com/25669562/54304401-58ab3580-45c5-11e9-80ed-e9481f9c1d3a.png)

Don't draw the perforation holes. They will be constructed later using the rectangular pattern

Now extrude the Sketch (Menu: Inventor->Create Model->Extrude [I, E]) along the normal of our Sketch (not revwersed) by 2 mm in only one direction without any taper angle (0°) and create a solid:

<IMG #TODO>

For the puch-holes we create a second 2D-Sketch on the XY-Plane (same options as our first Sketch):

<IMG #TODO>

Unfortunately FreeCAD only supports Radius Dimension constraint but no Diameter-Dimension constraint. Therefore I mostly use a construction line. I "pin" (fix point on curve) the end Points of the line on the circle and pin the center of the circle onto the line. Than I can add a Length-Dimension constraint to the line (thanks to [ChrisB](https://forum.freecadweb.org/memberlist.php?mode=viewprofile&u=5646) for this nice trick: [Diameter of a circle in Sketcher](https://forum.freecadweb.org/viewtopic.php?t=12438)).

Extrude the 2nd Sketch with the same Settings as the 1st Sketch.

<IMG #TODO>

Now we have to construct the "Punch-Tool". Create a rectangular pattern (Menu: Inventor->Pattern->Rectangular). But to verify our work I suggest to adjust the x value of the Array's X-Interval and set the value to 25 mm. The y value of the Array's Y-Interval we set to "-IntervalX.x" Therefore we have to click on the small f(x) button located on the right of the input-field.

Create a new iPart. In the dialog box that shows up, all objects of your construction with all properties are listed, that can use formulas. Checkmark all you want to be listed in your "Parateters" table. If you like, you can override the suggested name of the parameters and accept your setup by pressing ok.
      