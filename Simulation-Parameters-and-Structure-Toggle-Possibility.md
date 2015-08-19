### Simulation Sizes / Parameter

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

The only existing simulation sizes are the Nema-Engines. These values are from a single- and dualshaft Nema 17 Stepper-Engine with mounted 20tooth GT2 Pulley. 

*   //Simulation Parameter
*   drivex = 50; //Drive X (Value 0-100)
*   drivey = 50; //Drive Y (Value 0-100)
*   drivez = 50; //Drive Z (Value 0-100)

With these command you can "drive" your X / Y / Z Axes. They do not perfectly stop at their very physical end. I don't put much energy in this possibility, its just for check if something collides eventually. You can also find this commands in the very-important-commands Section.  