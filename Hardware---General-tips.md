## Step 1
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/hw-general/1.jpg)  
All the 3D files of Ono are available on GitHub: https://github.com/cesarvandevelde/Ono2  
Click the “Download ZIP” button in the lower right corner to download the files.  

These files can be viewed using the free eDrawings viewer:  
http://www.edrawingsviewer.com  
Use this as an aid while assembling the robot.  

## Step 2
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/hw-general/2.jpg)  
Nuts and screws are used extensively throughout the design of the robot. Screws are designated using a code, e.g. M3x20. The M means that the screw uses metric (as opposed to imperial) measurements. The first number is the nominal diameter of the screw, in millimeters. The second number is the length of the screw not including the head, also in millimeters. In Ono, nearly all nuts and screws are M3 (the only exceptions are the screws that are included with the servos). Often, these screws are screwed directly into the plastic. Because ABS plastic is a soft material, threads do not need to be tapped in advance.

## Step 3
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/hw-general/3.jpg)  
Hobby servos are used as Ono’s main actuators. These motors originate from the RC world, where they are used to control model cars or airplanes. These actuators have the advantage of being inexpensive and relatively easy to control. However, when using these actuators, some things need to be kept in mind:

* They have 3 wires: ground, 5V and signal. **Connecting any of these wires incorrectly will destroy the servo and could potentially damage the electronics as well.** The colors of these wires can vary. Common color codes include brown=ground, red=5V, orange=signal or black=ground, red=5V, white=signal.  
* Hobby servos have a limited range of motion. Usually, they are restricted to 180° of rotation. Beyond that, they hit a plastic tab inside the servo. These actuators cannot be used for continuous rotation, but they can be told to rotate to a certain and stay in that position.  
* To control them, a pulse-width modulation signal needs to be sent. The length of the pulse determines the angle of the servo. 500μs corresponds to minimum position (usually -90°), 1500μs corresponds to neutral position (0°), 2500μs corresponds to maximum position (usually +90°).  
* The gearbox of the servo is internally connected to a potentiometer, which is used to sense the position of the servo. As a result, **it is important to first put the servo in neutral position** before connecting a mechanism to the output shaft. Not doing so can result in unexpected behavior, such as the servo destroying itself because it cannot rotate further.  

## Step 4
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/hw-general/4.jpg)  
Some parts of the robot are 3D printed using a hobby-grade 3D printer. We print our parts on Ultimaker 2 machines, but the parts are designed so that they could be printed on most low-end FDM machines. The 3D printed parts usually have some small artefacts, such as stringing and blobs. These can be removed using flush cutters. Holes in 3D printed parts usually require some cleanup as well. Go through the holes with a small drill to clear any debris. Most holes are 3 mm in size, and can be cleaned up using a 3 mm drill.

## Step 5
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/hw-general/5.jpg)  
Laser-cutting is used extensively in the design of Ono. Most parts are cut from 3 mm ABS plastic. Most parts can be connected using the snap connectors, meaning no extra fasteners are required. All laser-cut parts have a code engraved in them, this is used to help identify the different parts during assembly. Eyebrow parts start with the code “EB”, eye parts start with “E”, mouth parts start with “M”, and frame parts start with “F”.