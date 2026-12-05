# Tutorial is work in progress

## Prologue - Installation

First, download the .zip file from the main page.

<img width="787" height="377" alt="image" src="https://github.com/user-attachments/assets/087fa7f4-5361-4055-8514-32396745f9de" />

***
Then navigate to ...\GarrysMod\garrysmod\data\expression2

<img width="609" height="379" alt="image" src="https://github.com/user-attachments/assets/bc3ffbbf-66f5-4103-a078-9a2fa8d1f1ae" />

<img width="711" height="85" alt="image" src="https://github.com/user-attachments/assets/486a770a-cf9d-4566-9e00-0cb4c40f710c" />

Finally, open the .zip file you downloaded and drag the "rsc_community_edit" folder into your "expression2" folder.

<img width="1111" height="299" alt="image" src="https://github.com/user-attachments/assets/e704b925-5952-4e62-a52d-bfba77e623f3" />


## Foreword
**T**his tutorial assumes you already have a built locomotive and understand the basics of Garry's Mod, it will not go in-depth on how to assemble one from scratch.

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/da77ac48-dd7a-4135-aecc-bdbecb6a44ef" />


# Section 1 - Config
We'll start with the configuration file of your locomotive - the most important part, from top to bottom.
If you're unsure where to get this information you can start at https://www.steamlocomotive.com/


You'll start with one config file inside of your install, an N&W S1a 0-8-0, we'll create a duplicate and rename it.

<img width="469" height="55" alt="image" src="https://github.com/user-attachments/assets/d375febc-ebf3-48ab-ba49-30e483fc1d6b" />


Start by changing the file path located at the top and clicking "Save As" at the top right. Ensure your file path is machine readable, no spaces and all lowercase.
<img width="633" height="249" alt="image" src="https://github.com/user-attachments/assets/3d6eb154-f283-4e51-9461-a770bfe6b463" />

Now, we'll go over the variables, starting with

**Name** - this is the full legal of your locomotive and will display on the chip's name when completed.

**Weight** - this is your weight on **__DRIVING AXLES__**, do not include the full weight.

**FoA** - Factor of adhesion, determines the slip point. Slipping point is determined by (1 / FoA) * Weight (see above).

**Diameter** - Wheel diameter. Make sure this is correct otherwise your exhaust sounds will be out of sync.

**Axles** - How many **DRIVING** axles your locomotive has.

**GearingRatio** - This is unused currently, but it will be used for geared locomotives such as a Shay.

**NumCompressors** - How many compressors you have. For every dual stage compressor add 1. For every single stage compressor add 0.5. Charge rate is 2 PSI * NumCompressors

**BoilerMaxPSI** - Maximum operating boiler pressure, anything over this number will pop the safety valves.

**PistonDiameter** - Diameter or "bore" of your piston.

**PistonStroke** - Stroke or "length" of your piston.

**CylinderCount** - How many high pressure cylinders you have. Do not include compounding cylinders as they don't demand any extra steam and tractive effort number should already account for them.

**CutoffMax / CutoffMin** - maximum and minimum of your curoff percentage.

**HeatingSurfaceArea** - Total heating surface of your firebox AND tubes in square feet.

**IHP_Efficiency** - How much indicated horsepower (IHP) you get per square foot of heating surface area.


**PStages** - This is your particle table. It can be as long or as tall as you want, the higher the table is, the lower the burn quality. Left is lowest velocity (closed throttle) and right is the highest (full throttle).
<img width="1197" height="165" alt="image" src="https://github.com/user-attachments/assets/fe9b6ff7-64e3-421f-b19e-2f4fe4686fe2" />


## We'll skip some of the basic sound variables for now as those are fairly self-explanatory.

**SequentialBarks** - if this is on, all of your slow-speed quarter barks will play in the order they appear - otherwise it's random order.

**SoundLevel** and **EchoLevel** - controls the distance at which your exhaust close-up and distant sound can be heard. EchoLevel should be higher than SoundLevel.

**QuarterSounds** - a table of single barks used at slow speed.

**ChuffLoops** - a table of your looping sounds to be played at specific wheel RPMs

**LoopThresholds** - the RPM threshold of your loops defined in ChuffLoops (see above). The length (no. of entries) should equal that of your ChuffLoops table.
