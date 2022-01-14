Need Statement:---

The “ball-sorting machine” is a work-in-progress concept of a purely mechanical machine capable of sorting balls by weight order using a selection of sorting algorithms.

INTRODUCTION : 

In  grinding  technologies  employing  ball  mills,  the  most  frequently  applied working elements are steel grinding balls. The efficiency of the milling process depends on the grinding ball size distribution. During work, grinding balls wear away, thus reducing their mass; their diameter is reduced, and,  sometimes, a loss of their spherical shape as well as cracks are observed.This loss is usually filled up with grinding balls having the largest diameter in a particular set of balls. However, this procedure leads to a change in the grinding ball size distribution, which  results  in  deterioration  of  the  milling  process  efficiency. All sorting machines that have been described in this work in more detail have certain common constructional elements. They include a hopper of the feeder and a  feeder  of  grinding balls,  classification  chutes and bulk  containers.  The element  that  makes particular  constructions different  from  each  other  is the sorting sub assembly. Based on the sorting sub assembly, modern grinding balls sorters  can  be  divided  into  classes:  roller  sorters,  drum  sorters,  drum-roller sorters. The remaining solutions are used sporadically or have been removed from  service.

Design Process:

During the process of design, we considered the location and orientation of the cup, the location of the ground pivots, the transmission angle, and power of the motor.We first constructed a 2-D mechanism in Solid works with concerns of the location and orientation of the cup, the location of the ground pivots, and the transmission angle. We generated a 2-D layout of the arena and three equivalent cups each with a support under it After finalizing our 2-D mechanism design, we further extended it into a 3-D model in Solid works in order to verify its manufacture ability and functionality. Furthermore, we imported this 3-D model into ADAMS to predict its behavior through simulation.

Transmission Ratio and Type Determination:

Transimission is critical for the DC motor to drive the mechanism. In order to determine a proper transmission ratio, we used three methods: inertia matching, gravity compensation, and cup resolution.Our final transmission design features a combination of aluminum and hardened brass spur gears which transfer torque from the motor output shaft to the input link. The use of gears for the transmission minimizes potential losses in efficiency and accuracy, while maintaining a small overall footprint and reliable operation.

Sensors:

The sensors used in this project include a 64 CPR two-channel Hall effect encoder, an Adafruit RGB Color Sensor, a Snap Action Switch (limit switch), and a Single Pole Single Throw (On - Off) Toggle Switch. These sensors work collaboratively with our Arduino Uno microcontroller board to achieve reliable and accurate control of our mechanism.

Controller Design:

A combined feed forward (gravity compensation) and feedback (PID) control was implemented on the mechanism.We applied a still motion on the leftmost and right most positions and obtained two values reflecting how much torque is required to hold our mechanism. Since our mechanism must be able to start its motion overcoming the gravity form both the leftmost and rightmost motion, this gravity compensation method is very important for the accuracy of our controller.

Final Testing Results:


After testing our mechanism many times, we need to assemble it to a real playing field for final testing. According to the rules, there are 5 minutes for us to setup the whole device. Since all the parts were assembled to the ground plate in advance, we just attached the ground plate to the playing field using four screws and four spacers. In the meantime, testing code was uploaded to the Arduino board using the provided computer and wires were connected to both the power supply and playing field.

![](https://www.imaginary.org/sites/default/files/styles/slideshow_630/public/top_assy.png?itok=oWRGUIVC)

Link Reference:--->

1. https://www.imaginary.org/hands-on/ball-sorting-machine#:~:text=The%20%E2%80%9Cball%2Dsorting%20machine%E2%80%9D,a%20selection%20of%20sorting%20algorithms.&text=Balls%20with%20different%20weights%20are,them%20simply%20using%20gravitational%20force.

1. https://create.arduino.cc/projecthub/Little_french_kev/color-sorting-machine-19ffb9


