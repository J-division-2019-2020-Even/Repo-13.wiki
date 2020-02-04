### Gathering Pertinent Information

### Need statement :
Annapoorna catering services wants an automatic food catering bot for a wedding function due to shortage of labours.

The catering service is facing shortage of labours for serving food for a wedding function.The solution that it has come up for this problem is to replace the labours by automatic food catering bots.It is a preferred choice because bots can perform the serving activity effectively and there will be conservation of human energy.

### Existing solutions 
* There are bots which work as waiters and serve food in hotel.
* There are robotic arms which serve the food.Disabled people can use this robotic arm to feed them food.
* There are food dispensing machines.


### Components and sub-components required
* Arduino mega 2560

The Arduino Mega 2560 is a micro-controller board based on the ATmega2560. It has 54 digital input/output pins (of which 15 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the micro-controller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.

![](https://5.imimg.com/data5/AT/EQ/MY-43948449/arduino-mega2560-r3-new-version-500x500.png)

* DC geared motor

This DC Motor – 30RPM – 12Volts can be used in all-terrain robots and a variety of robotic applications. These motors have a 3 mm threaded drill hole in the middle of the shaft thus making it simple to connect it to the wheels or any other mechanical assembly.These DC Geared motors with robust metal/Plastic gearbox for heavy-duty applications, available in the wide RPM range and ideally suited for robotics and industrial applications.

![](https://www.electronicscomp.com/image/cache/catalog/dc-geared-motor-center-shaft-white-gearbox-228x228.jpg)

* Stepper motor

A microcontroller or stepper motor controller can be used to activate the drive transistors in the right order, and this ease of operation makes unipolar motors popular with hobbyists; they are probably the cheapest way to get precise angular movements. For the experimenter, the windings can be identified by touching the terminal wires together in PM motors. If the terminals of a coil are connected, the shaft becomes harder to turn. One way to distinguish the center tap (common wire) from a coil-end wire is by measuring the resistance. Resistance between common wire and coil-end wire is always half of the resistance between coil-end wires. This is because there is twice the length of coil between the ends and only half from center (common wire) to the end. A quick way to determine if the stepper motor is working is to short circuit every two pairs and try turning the shaft. Whenever a higher than normal resistance is felt, it indicates that the circuit to the particular winding is closed and that the phase is working.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/28BYJ-48_unipolar_stepper_motor_with_ULN2003_driver.jpg/440px-28BYJ-48_unipolar_stepper_motor_with_ULN2003_driver.jpg)

* Robotic arm : A robotic arm (not robotic hand) is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.[1][2] The links of the manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effector and it is analogous to the human hand.

![](http://www.edgefx.in/wp-content/uploads/2014/12/Hardware-Robotic-Circuit-Components-Assembled.jpg)

**Working principle of a robotic arm:**[1]

* The robotic arm consists of servo motor which is used for angular rotations of the arm for catching items (to hold items, to release, to rotate, to place). This servomotor works on the principle of Fleming’s left hand rule and is controlled using the microcontroller programming technique 

* The transmitting end consists of push buttons which are used for sending commands to the receiver for controlling the movement of the robot in forward, backward, left or right directions. The receiving end consists of four motors that are interfaced to the microcontroller. Among these four motors, two motors are used for arm and gripper movement of the robotic arm kit and the other two motors are used for the robotic vehicle movement.

* This radio frequency transmitter acts as RF remote control; this RF technology with proper antenna can be used over a range of 200 meters (advantage of adequate range up to 200 meters). The receiver circuit decodes the encoded data received from the transmitter (which is given by the robotic arm controlling person or controller) before feeding it to another microcontroller for driving DC motors through motor-driver IC to perform the necessary operation. The main advantage of this robotic arm is its soft catching arm that is designed to avoid extra pressure on the suspected object for safety reasons.

      Table 1: Information collected from various sources
SL.NO|Component/Part used|Mechanism of part|Link
-------|---------------------|-------------------|----
1 | Aurdino mega | Programming the given task that is to be performed | https://www.arduino.cc/en/Guide/ArduinoMega2560
2 | stepper motor | Movement of the robotic arm with precise angular movements | https://learn.adafruit.com/all-about-stepper-motors/what-is-a-stepper-motor
3 | Electromagnets | Scan the coins or tokens and identify them | https://en.wikipedia.org/wiki/Electromagnet
4 | DC motor | Helps in movement of robotic arm | https://en.wikipedia.org/wiki/DC_motor
5 | Motion sensors | Move the robotic arm to specific area | https://www.safewise.com/resources/motion-sensor-guide/
6 | Containers | Store the given food material | https://en.wikipedia.org/wiki/Container
7 | Connecting cables | Make the necessary connection between components | https://buddymantra.in/connecting-wires/

### REFERENCES:
[1] https://www.youtube.com/watch?v=vyLI3OA0-J4

[2] https://www.instructables.com/id/ROBOTIC-ARM-Arduino-Controlled/

[3] https://www.youtube.com/watch?v=cH8hYpCJQzo

[4] https://www.youtube.com/watch?v=oaPLB37kdFw&feature=youtu.be

[5] https://www.youtube.com/watch?v=BudWQbkpA2I