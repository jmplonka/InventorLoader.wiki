# Motivation
Let's think about something like constructing a set of screws.
Ech screw with a different diameter and length.

# Options
* You can now create a part for each desired dimaeter and leng - could be time-consuming.
* Or much easyer: define a base screw and set up all parameters and their relation, define the parameters
for each variant. And - if necessary, define simply a new variant be appending a new set. Don't worry
creating Part-Variants will do the most of the work for you automatically.

# Technical information
Part-Variations, or simply iPart, allows you to vary the diameters of your construction (e.g. a screw) by a dedicated set of parameters (e.g. the length and diameter of the screw).

In principle you need two tables:
* The first table holds all used parameters (fixed and hinged). The value of the parameter can be used inside your construction by using formulas instead of the raw value.
* The second table consists of a unique name for your part variation an a defined set of varying parameters. 

Let's start with our construction ([download Costruction](../raw/master/Examples/Tutorial-iPart.Step01.ipt))
Create a new iPart. In the dialog box that shows up, all objects of your construction with all properties are listed, that can use formulas. Checkmark all you want to be listed in your "Parateters" table. If you like, you can override the suggested name of the parameters and accept your setup by pressing ok.
      