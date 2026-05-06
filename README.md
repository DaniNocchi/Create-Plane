## Description
I made a plane in Create Aeronautics and I decided to document some important stuff and calculate it's estimated autonomy.  
This ended up becoming a bigger document than I've expected.

#### Downloads
[Plane](https://downgit.github.io/#/home?url=https://github.com/DaniNocchi/Create-Plane/blob/main/plane.nbt) *This is a Create Mod schematic*  
[Modpack Used](https://downgit.github.io/#/home?url=https://github.com/DaniNocchi/Create-Plane/blob/main/Create%20Plane%201.0.0.mrpack) *This is a Modrinth Modpack*

## Keybinds and Frequencies
|Action|Keybind|First Frequency|Second Frequency| 
-|-|-|-
|Go Up | S | Magenta Concrete Powder | Lime Concrete Powder|
|Go Down | W | Magenta Concrete Powder | Red Concrete Powder|
|Turn Left | A | Pink Concrete Powder | Lime Concrete Powder|
|Turn Right | D | Pink Concrete Powder | Red Concrete Powder|
|Roll Left | Q | Orange Concrete Powder | Red Concrete Powder|
|Roll Right | E | Orange Concrete Powder | Lime Concrete Powder|
|Turn On/Off | None | Red Concrete Powder | Redstone Block|

## Energy Cubes
|Energy Cube|Max Capacity|
-|-
|Basic|1.6 MFE| 
|Advanced|6.4 MFE| 
|Elite|25.6 MFE| 
|Ultimate|102.4 MFE|

## Plane's Consumption
| Time | Consumption | 
-|-
|Tick|1.44 kFE|
|Second|28.8 kFE|
|Minute|1.72 MFE|
|hour|103.68 MFE|

*Consumption Rate is not affected by stress usage. These are the consumptions of 3 electric motors at 256RPM.*

## Estimated Autonomy
|Energy Cube|Time|
-|-
Basic | 55s
Advanced | 3m 42s
Elite | 14m 48s
Ultimate | 59m 15s

*These estimations are from the frame you turn the motors on to the frame you turn them off, as the consumption is not affected by the stress of the propeller or moving wings.*

*Time might vary because the motors and the cables store a bit of energy, making it consume a bit more energy when starting up.* 

## How to Set Up Correctly
This schematic has known issues when placed that cannot be fixed so here is the tutorial on how to fix the schematic after printed:

1. Remove the energy cube and replace with a new one.
2. On the energy cube, set all sides to "Input/Output" and make 
sure "Eject" is On.
3. Replace the middle cable, the one behind the middle motor 
(just break it and put it back in place).
4. Using a Configurator, right click the middle cable to turn on 
redstone sensitivity.
5. Below the Energy Cube, there is a Physics Assembler, just 
assemble the plane and that's it!

**BEFORE USING THE SCHEMATIC CHECK IF YOU HAVE ALL MODS BELOW INSTALLED**

## Mods Required
This plane was made in [NeoForge 1.21.1](https://maven.neoforged.net/releases/net/neoforged/neoforge/21.1.228/neoforge-21.1.228-installer.jar) and I did not test it in any other version, so this is the recommended version.

The mods listed below are the ones used in the plane. If any of the mods below require another mod to be installed, install them before playing. I will not list any mod that isn't part of the blocks used.

* Create
* Create Aeronautics
* Create Crafts & Additions
* Create Encased
* Create: Connected
* Create: Interiors
* Mekanism
