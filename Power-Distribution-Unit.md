![power distribution unit](https://github.com/cytan299/power_distribution/blob/master/pics/IMG_2708.jpg)

I got really sick and tired of plugging in five different wall-warts to power the equipment needed for my astrophotography setup and thus I decided to consolidate all my power supply needs into one unit.

The power distribution unit takes the output of a [240W slim line external power supply](http://www.amazon.com/Original-PA-9E-Replacement-adapter-Notebook/dp/B00AVMYMUG?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o02_s00) that spits out 19.5V to power a high efficiency [HDPLEX 160W ATX power supply](http://www.amazon.com/HDPLEX-DC-ATX-Power-Supply-16V-24V/dp/B00KVWHUXW?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00) built into a home made box.

The ATX supply gives me the usual 5V and 12V. The 9V linearly converted from the 12V. And the 15V required to drive my LX200 comes from linearly converting 19.5V input.

My box gives the following voltages:
* Three 5V@3A outlets
* Three 12V@1.5A outlets
* Two 9 V@1.5A outlets
* One 15 V@1.5A outlet. I used this to power my LX200 classic. 

Note: Although the front panel of my LX200 classic says that the voltage should be 18V, sources on the [web](http://www.skymtn.com/mapug-astronomy/MAPUG/Battery1.htm#anchor318436) recommend that a lower voltage be used to power it. Therefore I have reduced the voltage from 18V to 15V. Note: I was really shocked to measure >20V coming out from the Meade power supply for my LX200!

## Building the Unit

It's actually quite simple. There's really nothing too special about this design and so building it just takes the usual care, i.e. components inserted in the correct places etc. However, some of my cautions are listed below:

* Ring out the traces! I found one bad board with a short to ground from the same batch of pcbs.
* Solder in the lowest components first, like resistors and capacitors. Once the sockets are soldered on, it makes it a lot more difficult to solder these components flush to the pcb.
* Make sure that linear regulators have heatsinks and use silicon grease to make sure that there is good thermal contact between the regulator and the heatsink. The regulators are mounted on the solder side.
* The 24 position socket and the 2x 4 position sockets are mounted on the solder side.
* It is easier to get the LEDs lengths correct if you use the front cover as a guide.
* Some of the mounting screws have to be cut to length. I suggest using a [wire stripper](http://www.homedepot.com/p/8-in-Wire-Stripper-and-Cutter-and-Crimper-84-199/203860092) that has holes where you screw it into to be cut.

## Heat

One caution is that the 15V linear regulator does get quite hot! This is because of the stepping down from 19.5V to 15V requires a drop of 4.5V and the current required to power the LX200 is around 500mA (max). This gives means that the 15V regular can dissipate more than 2W! Therefore, it is imperative to have good heat sinking here. Good cooling is essential to prevent the regulator from thermally shutting down. This is one reason why I designed the box to have very good ventilation.

# Copyright
All the software, documentation, hardware that I have written is
copyright 2016 C.Y. Tan.

All software is released under GPLv3

All documentation is released under Creative Commons
Attribution-ShareAlike 3.0 Unported License or GNU Free
Documentation License, Version 1.3

All hardware is released under CERN Hardware Open License v1.2
