* printmode = true; // Printmode active
* printmode = false; // Show whole Structures (Printer itself - assembled) 

**if "Printmode" is active, following Structure commands will take effect if set "true":**
* printgff = false; // Print Groundframe Feeds (Print 1x)
* printgffd = 10; //Print Groundframe Feeds Distance (Distances between Feeds to Print)
* printifc = false; // Print Inner-Frame Compounds (Print 1x)
* printifcd = 10; //Print Inner-Frame Compound Distance (Distances between Compounds to Print)
* printiff = false; // Print Inner-Frame Feeds (Print 1x)
* printiffd = 30; //Print Inner-Frame Feeds Distance (Distances between Feeds to Print)
* printyab = false; // Print Y-Axis Bearing Structure (Print 2x (carefully, be sure Bearings - off))
* printyae1 = false; // Print Y-Axis Engine Structure left (Print 1x (carefully, be sure Engines - off))
* printyae2 = false; // Print Y-Axis Engine Structure right (Print 1x (carefully, be sure Engines - off))
* printzas1 = false; // Print Z-Axis Structure left (Print 1x (carefully, be sure Engines - off))
* printzas2 = false; // Print Z-Axis Structure right (Print 1x (carefully, be sure Engines - off))
* printxas1 = false; // Print X-Axis Structure left (Print 1x (carefully, be sure Engines/Pulleys/Bearings - off, Membran - on))
* printxas2 = false; // Print X-Axis Structure right (Print 1x (carefully, be sure Engines/Pulleys/Bearings - off, Membran - on))
* printxcarrier = false; // Print X-Axis Tool-Carrier (Print 1x)
* printtightenery = false; // Print Y-Axis Belt-Tightener (Print 1x)
* printtightenerx = false; // Print X-Axis Belt-Tightener (Print 1x)
* printdremelh = false; // Print Dremel Holder (Print 1x for Engraving)
*   printdremelhp1 = 2.0; //Dremel Holder Thread-Pitch (Standard)
* printdremelht = false; // Print Dremel Holder Test-Threads (3. Threads printdremelhp1/2/3) (Print 1x for Testing)
*   printdremelhp2 = 2.0; //Test Thread-Pitch 2
*   printdremelhp3 = 2.1; //Test Thread-Pitch 3
* printpenh = false; // Print Pen Holder (Print 1x for Drawing)
*   printpend = 10.4; // Pen Hole Diameter
*   printpendh = 30; // Pen Dome Height
* printautoblvl = false; //Print Auto-Bed-Leveling Structure
* printufs1 = false; //Print Upper-Frame left (Print 1x)
* printufs2 = false; //Print Upper-Frame right (Print 1x)
* printufbt = false; //Print Upper-Frame Belt Tightener (Print Methods on Display: true, false, all, slot) (Print 2x)
* printufdp = false; //Print Upper-Frame Deflektion Pulley (Print 2x)
* printufbs1 = false; //Print Upper-Frame bottom Structure (low) 1 (Print 1x)
* printufbs2 = false; //Print Upper-Frame bottom Structure (low) 2 (Print 1x)
* printufbs3 = false; //Print Upper-Frame bottom Structure (low) 3 (Print 1x)
* printufbs4 = false; //Print Upper-Frame bottom Structure (low) 4 (Print 1x)
* printufbs5 = false; //Print Upper-Frame bottom Structure (hight) 5 (Print 2x)
* printufbs6 = false; //Print Upper-Frame bottom Structure (hight) 6 (Print 2x)
* printufbses = false; //Print Upper-Frame bottom Emergency-Stop Structure (Print 2x, if Emergency-Stop needed)
* printufb1 = false; //Print Upper-Frame Bracer 1 (Print 1x)
* printufb2 = false; //Print Upper-Frame Bracer 2 (Print 2x)
* printufb3 = false; //Print Upper-Frame Bracer 3 (Print 1x)
* printufb4 = false; //Print Upper-Frame Bracer 4 (Print 1x)
* printufb5 = false; //Print Upper-Frame Bracer Sideways 1 (Print 8x)
* printcc1 = false; //Print Cable Clamps 1 (on Nema-Engine) (Print 2x)

### Important Notice on Printing:
The Braces after each Structure (Print X) describes, how many times you have to print the Structure shown. I made OpenScad turn the Model for correct printing, you just need to render/export as .stl and slice it!

### Important Notice on Diameters:
Be sure of what you printing, check your bearing sizes etc. Don't make them to loose, Aceton and hone down will help you later in assembly (Check http://reprap.org/wiki/HardyGraph for that). 