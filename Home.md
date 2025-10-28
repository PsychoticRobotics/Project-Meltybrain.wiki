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

Parts Dictionary:

Motors:

We use two brushless drone motors, one per wheel. Currently we run the [Emax ECO II 2807](https://emax-usa.com/products/eco-ii-2807-brushless-motor-1300kv-1500kv-1700kv), 1300KV.

There are two types of DC (direct current) motors: brushed and brushless.
Brushed motors are cheap but provide much less power for their weight.
Brushless motors are more expensive but provide much more power for their weight. We use drone motors because they are the most power dense at the size we need. 

ESCs (Electronic Speed Controllers)

Each speed controller takes in power from the batteries along the thick red and black wires. They also take in PWM from the light brown that goes to the three pin connector (the dark brown one is ground). The three black wires on the other side charge and discharge the electromagnets in the brushless motor.

Electronic speed controllers control how fast the motors go, with inputs from the microcontrollers and outputs to the motors. Currently the “meta” ESC firmware is AM32 because of its superior low-end control for brushless motors. We are using BLHeli_32 firmware, but this is a switch we should make this year.
The current rating for the ones we are using is 51 amps. We use ESCs that are built for drones because these don’t have large heat sinks. We don’t need large heat sinks since we only need to run for three minutes at most– heat dissipation is not important, so we can save weight for other parts.
The current rating for the ESCs are higher than the current that the motors use, since motors “suck” current from their power source, not the other way around.

Accelerometer
Track the acceleration along three axes. Anything that is revolving around an axis will feel centrifugal force, so we can use these to know how much force they are feeling, and therefore how fast the robot is spinning.
[SPI](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi/introduction) is faster than I2C so we will use SPI. We also use the 400g output range (the highest outputs it can take). The accelerometers take 3.3V and ground as inputs on those pins. A guide to the accelerometers we use can be found [here](https://learn.sparkfun.com/tutorials/h3lis331dl-accelerometer-breakout-hookup-guide).

Microcontroller
We use a Teensy, basically just an Arduino on steroids.

Battery
Currently we use two 4S LiHV batteries in parallel for the increase in current. We may move to 6S though. LiHV are the lithium batteries with the highest power-to-weight ratio. The “S” is the cell count, providing 4.35V per cell at maximum voltage.

Receiver
The receiver receives the radio signal from the transmitter (the RC controller) through the antenna, and communicates to the microcontroller how fast to rotate the robot and in what direction to translate.

On/Off Switch


Code


Rotation


Translation
 
Epoxy

“remzak” is Andrew Kazmer, one of Project Liftoff’s builders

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
