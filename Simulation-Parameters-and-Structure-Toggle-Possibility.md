## Simulation Sizes / Parameter

*   //Size for simulated Pulley on X-Axis Engine
*   spoxaw = 7; //Width
*   spoxad = 15; //Diameter
*   spoxah = 5; //Hole in Pulley
*   //Width for simulated Engines
*   weds = 48; //Width for simulated Engine Dual Shaft
*     wedss = 24; //Lenght of Front Shaft
*     wedse = 24; //Lenght of Back Shaft
*   wess = 48; //Width for simulated Engine Single Shaft
*     wesss = 24; //Shaft Lenght

These are the simulated Engines for every Axis in the Machine, every Structure will get its width parameter of a mounted Engine from this values. There is no option for separating engines of different axes at the moment! These values are from a single- and dualshaft Nema 17 Stepper-Engine with mounted 20tooth GT2 Pulley. 

*   //Simulation Parameter
*   drivex = 50; //Drive X (Value 0-100)
*   drivey = 50; //Drive Y (Value 0-100)
*   drivez = 50; //Drive Z (Value 0-100)

With these command you can "drive" your X / Y / Z Axes. They do not perfectly stop at their very physical end. I don't put much energy in this possibility, its just for check if something collides eventually. You can also find this commands in the very-important-commands Section.  

## Turn Structures ON/OFF
*   showtrod = true; //Show Threaded Rods
*   showsrod = true; //Show Smooth Rods
*   showbearing = true; //Show all Bearing
*   showbelts = true; //Show all Belts
*   showpulleys = true; //Show all Pulleys
*   showengines = true; //Show all Engines
*   showgfeed = true; //Show Groundframe Feeds
*   showzcarrier = true; //Show Z Carrier
*   showxcarrier = true; //Show X Carrier
*   showxtoolcarrier = true; //Show X Tool-Carrier
*   showupperframe = true; //Show Upper-Frame Structures

These Commands let parts of the whole Printer appear/disappear. Its very helpful for checking distances and fit of belts e.c.t 