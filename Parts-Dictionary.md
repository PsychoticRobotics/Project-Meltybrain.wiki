# Parts Dictionary

## Motors:

> We use two brushless drone motors, one per wheel. Currently we run the [Emax ECO II 2807](https://emax-usa.com/products/eco-ii-2807-brushless-motor-1300kv-1500kv-1700kv), 1300KV.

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