Hello teacher, instructor and maker!

This page is for you who want more insight into **KLARA**, a CAD, 3D-printing and electronics project. 

KLARA is a 3D-printed box where you place a few electric parts to make a keyring that glows when you press it. Its design is simple and intuitive, and you don't need to use high temperature instruments (soldering) to make KLARA glow. 


What do you want to do?
1. [MATERIAL: I need to buy stuff, like electric components and perhaps 3D-printer filament](https://github.com/TeglaTech/Klara/wiki/Material-(English))
1. 3D-PRINT: Let's make that keyring!
1. CAD
   - I'm all set and I want to create my own 3D design on top of the keyring.
   - (Bonus-level) [I want to mod the CAD-file]( https://www.tinkercad.com/things/hZGGhuIIOhJ ). I'm gonna make KLARA even better!
1. Electronics
   - I want to make my KLARA light up
   - Electronics is curious. Tell me more.
1. Help! It's not working. :((
1. Who is Klara anyways?


## Print the keyring
The KLARA CAD model was generated in Autodesk's [TinkerCAD]( https://www.tinkercad.com/ ). TinkerCAD is a browser-based, free 3D-design tool. It's a good software to start CADing in. In TinkerCAD, you can export and download the KLARA 3D-files, modify the KLARA design and even order KLARA 3D-prints if you don't have a 3D-printer of your own.

There are different kinds of 3D-printers. Find out how to work the one you have. At the Stockholm Makerspace, we have Ultimaker 2+. Ultimakers prints a 3D-model slide by slice, and the TinkerCAD model needs to be pre-parsed in terms of slices so that Ultimaker understands it. KLARA was sliced in [Cura 15.04.6](https://ultimaker.com/en/products/ultimaker-cura-software) using default settings for normal quality print and brim. KLARA is printed in a common 3D-print plastic called PLA, specifically Innofil3D PLA filament with 2.85mm diameter. You modify the temperature settings on the 3D-printer according to your material, so that it melts at the printer head and solidifies at the printer bed where your model is made. For KLARA, standard PLA-settings were used: 210C print head and 60C bed.

#### Get the 3D-model file
How many keyrings do you want to print off?

Just one for me: [Get from TinkerCAD]( https://www.tinkercad.com/things/encvok8OsnT )  [Download STL-file](https://github.com/TeglaTech/Klara/blob/master/3Dfiles/KLARA_%201%20keyring.stl)
6 keyrings please: [Get from TinkerCAD]( https://www.tinkercad.com/things/dRj3JJfcXwC )  [Download STL-file](https://github.com/TeglaTech/Klara/blob/master/3Dfiles/KLARA_%206%20keyrings.stl)

## Electronics
Check out this [on-line simulation of the circuit]( https://www.tinkercad.com/things/g7BBVulhj2g ).

Cupper conducts electricity. Instead of using wires or metal heated to over 200C (_solder_, which is classically used for circuits), adhesive cupper tracks are laid down inside the KLARA keyring to connect the components. 

Use a multimeter to see if parts of the KLARA circuit works.

#### How long will my battery last?
3V make the colour-changing LED use about 10mA, so with the 250 mAh coin battery, it'll last you 25h (250 mAh / 10mA). BUT because you need to push the button to close the circuit (make the circuit work), the KLARA will last **a Lot** longer than a day.



_Knapp_ is Swedish for button.

## Who is Klara?
KLARA was designed by [Caroline Dahl](https://www.linkedin.com/in/carolinedahl/) for the [Stockholm Makerspace](https://www.makerspace.se/) + [MakerTjej](http://www.makertjej.se/) workshop at [Tekla](http://www.rollingstone.com/music/news/robyn-to-perform-at-second-tekla-fest-encouraging-women-in-technology-20160218), an awesome one-day tech festival for girls in Sweden. KLARA is named after Caroline's cute god daughter, also made in Sweden in 2017.

#### Versions
The original Tekla design was tested out by 30 kids in spring 2017. It was then modded during a trip through the US and the current version was first put together at the Department of State in Washington and subsequently given away to schools in Syracuse NY as well as women from ChickTech, India, Kathmandu's makerspace Karkhana, Kazakhstan and South Korea.