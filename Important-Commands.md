# Important Commands

## Basic Commands

* $fn = 80; //Whole Resolution of the Models 

This defines the resolution of all cylindrical objects - the more the smoother the print at the end - keep the value low while you take modifications on your printer - OpenScad can be very slow with this ;-). Hint: Press F12 for View -> Thrown Together in OpenScad, than take your view angle and change back to F9 (OpenCSG).

* usemembran = true; //Needed for Printing difficult Areas (Do not Print without this Function = true)

Without that set "true" while extracting the STL Files, your printer will not be able to print every part without problems. Because this function places a thin Membrane at the thickness of command `membranthick = 1; //Thickness of the Membran-Layer (1 - recommended)` at places where your extruder wants to print in the air.

* usetwosmoothrods = true;

This Command intercept the second smooth-rod at the Y-Axis. I simply not used this function (i just placed it for some testing modification but it never took its place) maybe some other day ;-). Please keep it "true"

## Global Size Definitions

* dotr = 8; //Diameter of Threaded Rods of Groundframe
* dotra = 0.5; //Additional Diameter of Threaded Rods of Groundframe and other Structures

This is the size of the whole Frame-Structure made of Threaded Rods. "dotra" is its additional value for space within the printed Structures for readjustments. The value of "dotra" : 0.5 is my value for a perfect printing. 

* aotr = 12; //Add of Threaded Rod at the ends for Nuts and Spacers

This is the additional space at the ends of the Threaded Rods for additional Nuts and Spacers. I got some good results with that value of 12, add more if you want more space for readjustments. (Warning: I took this for 8mm Threaded-Rods, you need more at a bigger rod diameter). 

## Simulation Parameter

*   //Simulation Parameter
*   drivex = 50; //Drive X (Value 0-100)
*   drivey = 50; //Drive Y (Value 0-100)
*   drivez = 50; //Drive Z (Value 0-100)

With these command you can "drive" your X / Y / Z Axes. They do not perfectly stop at their very physical end. I don't put much energy in this possibility, its just for check if something collides eventually. You have to check this until you print extract your stl files for printing!!!


***

Under Construction ...