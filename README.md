# Unity Toolhead

> [!NOTE]
> This toolhead has a user projects thread in the Monolith discord server. If you have any comments or feedback feel free to come talk.

Unity is a toolhead that aims to provide a good balance of compatibility and performance with minimal build volume loss.
 - A single 3628 fan and CFD backed ducts provide ample part cooling
 - Small XY footprint, full XY travel
 - Excellent center of mass (COM)
 - (Can be easily made) compatible with a variety of hotends and extruders
 - Weighs ~400 g (depends...)  

![](https://github.com/MonkeyBonkey22/Unity-Toolhead/blob/1a11ffeed84080dba150b9ec02293266f9b2575a/Images/Banner.png)
![](https://github.com/MonkeyBonkey22/Unity-Toolhead/blob/1a11ffeed84080dba150b9ec02293266f9b2575a/Images/Toolhead.png)

## Compatibility
| Component | Support | Notes |
|--|--|--|
|Rails|MGN12H|N/A|
|Belt Path|Monolith|N/A|
|Belts|6-10mm|N/A|
|Hotend / Extruder|See below|These are the only officially supported hotends, more can come with later releases. User-mods may be available, but performance is not guaranteed.|
|Probes|Cartographer / Beacon|Support for other probes not planned.|
- Hotends:
	- Chube Air
	- Chube Compact (Files not out yet)
	- Dragon Ace Volcano
- Extruders:
	- Sherpa Mini (No K-Face)
	- Orbiter 2.5 (With braces)

> [!CAUTION]
> This toolhead WILL collide with the rear leadscrew on a stock Voron Trident Z assembly. 

## What files do I download?
- Instead of having a different STL for every single combination,  there is a .step file that corresponds to each different hotend.
	- The .step file includes a modified "main body" and "core", and a modified fan duct if necessary (if not, just use the standard fan duct).
- Users shall download the .step file for their hotend, and then also download the cut tool for their extruder of choice, and they shall use the cut tool to create the geometry necessary to support their extruder of choice.
	- Why did I do this?
		- This system drastically reduces the amount of files I must manage and export each update. Extruder cut tools should be good to use regardless of what version of the main body you are using.

## Printing
- Minimum 4 walls, 4 shell layers, 30% infill.
- Preferably something fiber filled.
- PET-CF (**annealed**) is a great choice.
- Calibrate your shrinkage, dimensions are tighter compared to Voron parts.

## BOM
- I recommend using M3 OD7 washers everywhere you can. Bolts used on the extruder may not have enough space for M3 OD7 washers, this is intentional because there is not much clearance for washers anyway.
- Check the CAD to see how things go together.  

|Component|Qty|Purpose / Notes
|--|--|--
|Hotend of Choice|1|See below for what bolts to use
|Extruder of Choice|1|See below for what bolts to use
|3628 axial fan|1|Preferably Delta FFB03612EHNYC
|2510 axial fan|1|Hotend cooling
|M3x16 SHCS|2|Belt clamps
|M3x40 SHCS|4|3628 fan & duct mounting
|M3x20 SHCS|4|Main body to MGN12H
|M3x12 SHCS|1|Probe mount brace
|M3x6 Ultra Low Profile SHCS|2|Probe mounting
|M2.5x14 SHCS|4|HEF Mounting
|M2.5 OD3.5 Heatset Insert|4|HEF Mounting
|M3 OD5 L4 Heatset Insert|10|PC fan / Probe / HEF
|M3 Square Nuts|2|Belt clamps

### Extruder Mounting
 - Orbiter 2.X
	 - M3 Square Nuts (x4)
	 - M3x16 SHCS (x4)
	 - M3x35 SHCS (x1)
	 - M3x20 BHCS (x1)
	 - Printed Braces (x1)
	 - M3 Hex Nut (x1)
	 - M3 Washer (x1)
  - Sherpa Mini
  	 - M3x12 SHCS (x2)
	 - M3 Square Nut (x2)
 	 - M3 Washer (x2)

### Hotend & HEF Mounting
 - Chube Air
	 - M3x35 SHCS (x4)
	 - M3 Washer (x4)
	 - M3x12 SHCS (x2)
 - Chube Compact (Files not out yet)
	 - M3x50 SHCS (x4)
	 - M3 Washer (x4)
	 - M3x12 SHCS (x2)
  - Dragon Ace Volcano
	 - M2.5x40 SHCS (x4)
 	 - M2.5 Washer (x4)
	 - M3x12 SHCS (x2)

## Thanks to:
[Trinity](https://github.com/WV-design/Trinity-toolhead/) for the duct, naming, and readme.md structure inspiration  
[Dreadnaught](https://github.com/Thescarecow/Dreadnaught-Toolhead/) for the core structure inspiration  
HydroGucci for well appreciated testing and feedback  
Anyone who helped in the making of [P4T](https://github.com/MonkeyBonkey22/P4T)  
Anyone who has given feedback  
