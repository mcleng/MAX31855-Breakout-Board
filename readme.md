<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg">
  <img alt="McLaughlin Engineering: MAX31855 Breakout Board, thermocouple breakout board" src="images/banner-light.svg" width="100%">
</picture>

> **Archived.** This project is no longer maintained or sold. The files stay here for reference. See [mclaughlin.engineering](https://mclaughlin.engineering) for current work.

MAX31855 Breakout Board
=======================

This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.

	
Designed by McLaughlin Engineering.


![Version 1.0 board, with the original small SMT header](images/board.jpg)

*Version 1.0 board, with the original small SMT header*

![Board layout](MAX31855-Breakout-Board.png)

Summary
-------

This is a simple low-cost breakout for the MAX31855 thermocouple to digital interface from Maxim.  Rather than using a standard SOIC to DIP adapter, you can use this handy breakout to connect a thermocouple and the recommended cap for the IC is already included.  Comes with SMT soldering complete and headers loose.  Also included is a 4050 level shifter for using the chip with 5V systems.

**CAUTION: The MAX31855 is for 3.3V only! If connecting to a 5V system, you must use a level shifter!!**

Tutorial
--------

It is simple to get everything up and running.

1.	Install a header or solder jumper wires to the pin connections
2.	Connect a K-Type [Thermocouple](https://en.wikipedia.org/wiki/Thermocouple) to the terminals
3.	Wire the necessary connections to an Arduino or other micro controller, the bare minimum connections are +V, GND, SCK, SO, CS  **CAUTION: The MAX31855 is for 3.3V only! If connecting to a 5V system, you must use a level shifter!!**
4.	If using an Arduino, load one of the samples from the [MAX31855 Arduino Library](https://github.com/mcleng/MAX31855_Library) and you should see temperature information in the serial console. With other micro controllers you can access the chip using a standard SPI interface. See MAX31855 data sheet for more details.


Board Specs
-----------

*	Dimensions: 0.6" x 0.5"
*	Chip: MAX31855
*	Voltage: 3.3V
*	Header: 1x3 (2) 0.1" Pitch


Versions
--------

### Version 1.1

Primary change with this version was to remove the small SMT header with  more standard 3.5mm screw terminal.

* Updated the layout and routing for the new terminals
* Kept the existing DIP layout
* Overall footprint reduced to 0.6" x 0.5"

#### Board Specs

*	Dimensions: 0.6" x 0.5"
*	Chip: MAX31855
*	Header: 1x3 (2) 0.1" Pitch


### Version 1.0

Initial version of the board with a small SMT header. <small>Licensed under OSHW</small>

* 	Initial release under Eagle 6.1 on Github
*	DIP format for easy breadboarding
*	Recommended cap is included on the breakout
*	Production dates: 05-2011

#### Board Specs
*	Dimensions: 0.6" x 0.6"
*	Chip: MAX31855
*	Header: 1x3 (2) 0.1" Pitch
