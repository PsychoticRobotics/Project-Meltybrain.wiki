### New member / first meeting stuff:

* Learn how the bot works

Join these:
* [GitHub](https://github.com/PsychoticRobotics/Project-Meltybrain/tree/main)
* Discords: 
* [Roboclub](no link at the moment since this repository is public, will put a link once people need verification to get in the server)
* [CMCR](no link at the moment since this repository is public, will put a link once people need verification to get in the server)
* [NHRL](https://discord.gg/YQnjsfvU)
* [Hockey Pucks of Death (this one is not a permanent invite so the link is probably out of date)](https://discord.gg/bbWmDaqX)
* Spreadsheet (no link at the moment since this repository is public)
* This Google Doc (no link at the moment since this repository is public)

Plans for this year
* Two bots
* Come back with ideas
* Bot name
* Mechanical stuff
* Electrical stuff
* Software stuff

**Fun meltybrain (or tangentially-related) videos:**
* [Project Liftoff AI Video](https://www.youtube.com/watch?v=Mr1YULNlAnE)
* [Deep Melt Autonomous Demo](https://www.youtube.com/shorts/s5MBdRCK_0U)
* [Bloodsport Telemetry Example](https://youtu.be/Dapd9qcn088?feature=shared)

Rotation


Translation

To Do:
Goal: Translational motion with the current parts
Mechanical:
CAD for the inside of the TPU shell
Electronics:
Schematic, [teensy](https://www.youtube.com/watch?v=QdAuWOfOTE4) stuff
Soldering, wire management
Software/Physics:
Annotate Code
SimpleMelt
Testing and troubleshooting
Goal: Testing new stuff. Experimental phase.
Mechanical:
Different motors testing
Different cleats/wheel solutions testing
Downforce idea
Weapon shape testing
Materials testing
Battery testing
Electronics:
Magnetometer testing
IR beacon/receiver testing
Any other sensor ideas
Telemetry
Software/Physics:
Filtering the data from sensors as well as possible
Simulations, [ROS](https://www.youtube.com/watch?v=MWKnMPX0Yjg)?
Movement simulations (like the Mathematica one)
External movement (tracking what is around the arena)
Goal: Complete overhaul once things actually work… just… it will be better. After this, everything will just be fine tuning.
Mechanical:
CAD for a shorter and higher MOI design
TBD, will know more after the experimental phase.
Constant durability checking
Electronics:
Make everything into a PCB
Constant reliability checking
Software/Physics:
Basic autonomy
Eventually, making the robot learn from its past fights




Mechanical
Traction and/or downforce
Making sure we don’t slip and slide around.
Small project: Cleats
Durability
The holy grail of combat robot design.
Small project: 3D Printed TPU buffers for inside the chassis
Height
Being as short as possible, while still being able to hit other robots.
Must leave space for the electronics.
Nothing at the moment can be changed with regard to the height.
Moment of Inertia
How much weight is on the outside of the robot – the more the better.
Drive Power/Control
How much drive power do we need? How to get the most for the weight of the motors/wheels.
Ground clearance
Being as low to the ground as possible without scraping the ground or getting stuck
Impactor shape
What shape will do the most damage?

Everything boils down to maximizing kinetic energy storage while staying durable.

Mechanical To Do:
Cleats challenge
3D Printed TPU buffers for inside the chassis
Four motor idea (two per wheel): Smallest viable motors I could find were around 25mm diameter, 2006 stator size. Most viable motors were 28mm though: which could be propdrive or something similar with just one motor. AOS Supernova?? (probably no)
Crazy eight motor idea (four per wheel?!?!?!?), 1207 or [1408](https://www.flashhobby.com/a1408-1-5-brushless-dc-motor.html) stator size
Horizontal (pancake) motor idea, bevel gears: SunnySky V2806, SunnySky V4004
None of the SunnySkys have enough power but supposedly they’re the only viable pancake motors
Horizontal (sideways wheel) idea: SunnySky V4004
None of the SunnySkys have enough power but supposedly they’re the only viable pancake motors
Cambered wheels idea: not viable
If you tilt any of the motors, they will only get taller
Most viable idea is likely SunnySky V4004 (or something similar) with bevel gears and the shaft taken off
But if that doesn’t work, it’s likely that we’ll just have to keep the same/similar height
28XX motors would be the absolute limit though in terms of diameter in the normal orientation
Electrical
Sensors
How fast are we spinning? Which way are we facing? 
Where are we? What is around us?
Accelerometers
IR sensors
Magnetometers
Gyroscopes
Motor sensors
Wheel sensors
Microcontroller
Working with Teensy 4.0: Coding in C and/or C++
If we get enough code, we’ll switch to a 4.1. Not yet though since they have the same speed and every gram matters.
Telemetry: What to return?
Voltage, current, whether or not motors/ESCs are working
Rotation speed
Position (x-y-z)
Translation velocity
Translation acceleration
Capacitors, resistors, MOSFETs
We don’t currently use them but it’s possible we will? I don’t know.
LEDs
We use these. They flash at the instant that they are lined up with the direction we are going.
PCB Design
Once we finalize which sensors and microcontroller we are using, everything should go on one PCB


Everything boils down to getting the best data possible.
Research protocols: PWM vs MultiShot, DShot, ProShot
Accelerometers
Magnetometers
IR Beacon/Receivers
PCB
Once everything is finished… 


Software / Physics
* Filtering the data as well as possible
* Kalman Filters?
* Code
* Python simulation?
* Input: Graph for each of the wheel speeds
* Output: How the bot moves, diagram, vectors, position graph.
* Greater simulation for where everything is.
* How fast should each wheel move at each point in the robot’s rotation?

Everything boils down to filtering the data as well as possible and making the robot translate as fast as possible.

Once everything is finished… autonomy.
The robot will make its own decisions as to where it moves
https://medium.com/@koko0915/differential-wheeled-robot-with-python-simulation-80297d60786d

Software To Do:
Python simulation, mathematica instead?
