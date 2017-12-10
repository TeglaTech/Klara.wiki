Hello teacher, instructor and maker!

This page is for you who want more insight into **KLARA**, a CAD, 3D-printing and electronics project. 

KLARA is a 3D-printed box where you place a few electric parts to make a keyring that glows when you press it. Its design is simple and intuitive, and you don't need to use high temperature instruments (soldering) to make KLARA glow. 


What do you want to do?
1. MATERIAL: I need to buy stuff, like electric components and perhaps 3D-printer filament
1. 3D-PRINT: Let's make that keyring!
1. CAD
   - I'm all set and I want to create my own 3D design on top of the keyring.
   - (Bonus-level) [I want to mod the CAD-file]( https://www.tinkercad.com/things/hZGGhuIIOhJ ). I'm gonna make KLARA even better!
1. Electronics
   - I want to make my KLARA light up
   - Electronics is curious. Tell me more.
1. Help! It's not working. :((
1. Who is Klara anyways?


## Material
#### How much is it?
The material cost per keychain is about $3.50.
The budget you need to buy a set of each part below (for making many keychains) is circa $50 + postage.

#### Where do I get parts?

###### Filament
Get any colour and material you like. Preferably the KLARA lid should have transparency, so you can see the LED light up.
We use Innofil3D 2.85mm Natural PLA for the lid in an [Ultimaker 2+](https://ultimaker.com/en/products/ultimaker-2-plus) and hot pink PLA for the base (thanks to [Syracuse University Makerspace](http://makerspace.syr.edu) for printing these!). Or why not try a [glow-in-the-dark filament](https://www.innofil3d.com/product/innoglow-natural-2-85mm-500gr/) KLARA base? :)

**Cost** A roll of 0.75kg filament is roughly $35. Makes many, many keyrings.

###### Button
Sparkfun’s [tactile button](https://www.sparkfun.com/products/10302).
If you're curious, check out [the data sheet](https://www.sparkfun.com/datasheets/Components/Buttons/TSA12110%20TACT%20SWITCH.jpg) with exact dimensions. Are you in Sweden? Order [here](https://www.lawicel-shop.se/tactile-button-assortment) instead.

**Cost** $5 for a set of 12 buttons ($0.42 each)

###### Battery
Use _a coin cell battery_, a 3V Lithium CR2032 type battery (250 mAh). It will last you, like, Forever. NB not all round, small batteries work; it needs to be a CR2032. That's because the KLARA lid is designed to push down on a CR2032 battery to create a robust circuit. Buy in your local store, or at e.g. [Sparkfun](https://www.sparkfun.com/products/338).

**Cost** About $2 each.

###### LED
Any normal 5mm LED with 2 legs will work. Adafruit's colour-changing ones are the most fun. Check out [Adafruit](https://www.adafruit.com/product/679) or [Lawicel in Sweden](https://www.lawicel-shop.se/diffused-5mm-fast-fade-rgb-led-10p).

**Cost** $5 for a set of 10 colour-changing LEDs, i.e. $0.5 each.


###### Adhesive cupper tape
The design is made for 5mm wide cupper tape, but if you have wider cupper tape, you can of course cut it to fit KLARA.
Order tape from [Sparkfun](https://www.sparkfun.com/products/13827), [Adafruit](https://www.adafruit.com/product/1128) or [Lawicel in Sweden](https://www.lawicel-shop.se/copper-tape-5mm-wide-15m-long).

**Cost** $4 for 15m. Just like the 3D-printer filament, 15m is going to last you a loong time. You use about 0.01m for a keyring, i.e. less than 0.3 cents' worth.

###### Coin Cell Battery Holder
The battery needs to make a good connection with the rest of the KLARA circuit, so you'll need a battery holder. The cheapest KLARA-compatible battery holder we could find is this Connfly one for CR2032 batteries sold by TME. Ship to [Sweden](https://www.tme.eu/se/details/ds1092-10-w6l/batterier-fack-och-hallare/connfly/) or [elsewhere](https://www.tme.eu/en/details/ds1092-10-w6l/batteries-holders/connfly/).

**Cost** $0.3 each



## Print the keyring
The KLARA CAD model was generated in Autodesk's [TinkerCAD]( https://www.tinkercad.com/ ). TinkerCAD is a browser-based, free 3D-design tool. It's a good software to start CADing in. In TinkerCAD, you can export and download the KLARA 3D-files, modify the KLARA design and even order KLARA 3D-prints if you don't have a 3D-printer of your own.

There are different kinds of 3D-printers. Find out how to work the one you have. At the Stockholm Makerspace, we have Ultimaker 2+. Ultimakers prints a 3D-model slide by slice, and the TinkerCAD model needs to be pre-parsed in terms of slices so that Ultimaker understands it. KLARA was sliced in [Cura 15.04.6](https://ultimaker.com/en/products/ultimaker-cura-software) using default settings for normal quality print and brim. KLARA is printed in a common 3D-print plastic called PLA, specifically Innofil3D PLA filament with 2.85mm diameter. You modify the temperature settings on the 3D-printer according to your material, so that it melts at the printer head and solidifies at the printer bed where your model is made. For KLARA, standard PLA-settings were used: 210C print head and 60C bed.

#### Get the 3D-model file
How many keyrings do you want to print off?

Just one for me: [Get from TinkerCAD]( https://www.tinkercad.com/things/encvok8OsnT )  [Download STL-file](https://github.com/TeglaTech/Klara)
6 keyrings please: [Get from TinkerCAD]( https://www.tinkercad.com/things/dRj3JJfcXwC )  [Download STL-file](https://github.com/TeglaTech/Klara)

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