# TEVO Tarantula 3D printer
This guide assumes some familiarity with 3D printers in general. This guide will mostly contain links to resources that are much better than what I could write. 

**IMPORTANT:** *As of 19/03/19 the bed is calibrated to be 0.1mm lower than necessary. Please reflect this in the slicer with a -0.1mm offset in the z axis* 

## How to Setup
If the printer has not been used in a long time or has been printing poorly, first make sure the bed is level. Do this by moving the print head to a corner and adjusting the bed height with a screwdriver until moving a piece of paper between the print head and the bed offers slight resistance. Repeat this for the other 3 corners. 

Once this has been done use your favourite slicer (a slic3r profile is supplied in this repository) to print [this object](https://www.thingiverse.com/thing:34558). Make sure you scale the object in the slicer to get full bed coverage.

After this you can use the following objects for additional testing:

- [3D benchy](https://www.thingiverse.com/thing:763622)
- [All in one calibration test](https://www.thingiverse.com/thing:2806295)

In generally if the bed is level and a Benchy prints out without issues the printer is ready to go! However if there are issues with the benchy the all in one test or a [stringing test](https://www.thingiverse.com/thing:2080224) to refine [retraction](https://www.simplify3d.com/support/print-quality-troubleshooting/#stringing-or-oozing) be required (see the troubleshooting section). 

If dimensional accuracy is required then use the [Cali Cat](https://www.thingiverse.com/thing:1545913) to calibrate your dimensional accuracy. A longer tutorial on dimensional accuracy can be found [here](https://all3dp.com/2/3d-printer-tolerance-test-and-improve-your-3d-printer-s-tolerances/).
## How to Print
For PLA a head temp of 210 and bed temp of 65 is recommended

1. Load your gcode to the SD card
2. Scroll and select print file
3. Select your file


## Troubleshooting
Here is a [quickstart guide](https://tevonewbieguide.weebly.com/) for the TEVO tarantula. 

Here is a basic rundown of [common 3D printer problems](https://www.simplify3d.com/support/print-quality-troubleshooting/). 


