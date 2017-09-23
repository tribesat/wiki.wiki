# Sensors
We still do not know a lot about the satellite, but that doesn't mean it is too early to start looking at sensors!

We are going to compile a list of different options for each sensor type, and record some basic information about them. Then we will choose the best one once we more about the whole system. For now we are going to focus on inertial measurement units (IMUs) and temperature sensors, because we know they are going to be on the board no matter what. Feel free to look at more exotic sensors if you want though!

To contribute to the list:
1. Find a sensor chip
2. Go to the tab on the spreadsheet for that sensor type, or create a new tab
3. Skim the datasheet and enter the relevant information

### [Click here for the list of possible sensors](https://docs.google.com/spreadsheets/d/1esHGaLoWZgjCnQpLkwzoGwHIn_805Ob6ujgM1pI0YQ0/edit#gid=0) 

## How do I find sensor chips?
There are a couple ways to do this:

The easiest is to just Google for it. You can also go on [Sparkfun](https://www.sparkfun.com/) or [Adafruit](https://www.adafruit.com/) and see what they use in their products.

The best is to look on [Digikey](https://www.digikey.com/). The problem is Digikey can be hard to search and browse. **[Here is a tutorial on how to use Digikey to identify chips](https://github.com/tribesat/wiki/blob/gh-pages/documents/digikey_tutorial.pdf)**.

Standard filters to use:
* Packaging: Bulk, Cut Strip, Cute Tape, Tray, Tube
* Part Status: Active
* Mounting Type: Surface Mount
* Voltage - Supply: Either 3.3V or 5V in the range
* Output Type: Anything that says I2C, SPI, or 1-wire

## Okay I found something, where do I find the information for the spreadsheet?
The datasheet!

If you have never read a datasheet before don't panic. They look scary, but they're not that bad. 

**[Click here for an annotated datasheet!](https://github.com/tribesat/wiki/blob/gh-pages/documents/Annotated_LSM9DS1_Datasheet.pdf)** This will walk you through how to find the information we need.