# Building a camera-based FIP setup in 2023
This walk-through will help you build a camera-based FIP system as was first presented by Christina Kim in [this](https://www.nature.com/articles/nmeth.3770) paper and simplified by us.  With this system you can record from up-to 7 fibers simultaneously. The system is highly flexible and can be conveniently adapted to record from different color fluorophores or for simultaneous optogenetics.

Note: If you don't feel like building your own system, a pre-build version of this system is available from [NeuroPhotometrics](https://neurophotometrics.com/).

## Parts
See the "parts_list" Excel sheet on this same Github.

## Overview
You are essentially building a rudimentary epifluorescence microscope. A computer (Arduino, or National Instruments pulse generator) generates alternating pulses that trigger LEDs. That same pulse generator generates the pulses that trigger a camera to take pictures of a fiber bundle. Individual fibers are then cropped from these pictures and the pixel intensity is recorded.

## Building process
### Step 1, overview of the filter set for a 470/405nm setup:
![overview of the filters](https://github.com/handejong/Fipster/blob/master/Images/building_stage_1.jpg?raw=true)

### Step 2, Install the dichroic mirrors:
![Installing the dichroic mirrors (don't break them).](https://github.com/handejong/Fipster/blob/master/Images/building_stage_2.jpg?raw=true)

### Step 3, Install other filters:
***note:*** It is possible to 3D print these cubes. The 3D CAT files are on the Thorlabs product website.
![Nice clean filter cubes.](https://github.com/handejong/Fipster/blob/master/Images/building_stage_3.jpg?raw=true)

### Step 4, Install the collimator adapters, the lens and the objective:
![Your objective might be different. See what you can find om Ebay.](https://github.com/handejong/Fipster/blob/master/Images/building_stage_4.jpg?raw=true)

### Step 5, Install the collimators and the cage:
The cage is what let's you move the adapter that contains the fiber bundle, this is how you bring the fiber bundle into focus.
![Collimators and the cage](https://github.com/handejong/Fipster/blob/master/Images/building_stage_5.jpg?raw=true)

### Step 6, Finish building the cage:
![Complete cage](https://github.com/handejong/Fipster/blob/master/Images/building_stage_6.jpg?raw=true)

### Step 7: connect the LEDs:
![LEDs and a million cables](https://github.com/handejong/Fipster/blob/master/Images/building_stage_7.jpg?raw=true)