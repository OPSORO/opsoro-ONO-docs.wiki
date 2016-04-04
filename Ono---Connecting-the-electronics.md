| Tools          | Components                                   |
|----------------|----------------------------------------------|
| Screwdriver    | 1x Raspberry Pi B+                           |
| Hex key 2 mm   | 1x OnoHAT board                              |
| Hex key 2.5 mm | 1x WiPi wifi stick                           |
|                | 2x Laser-cut spacers                         |
|                | 4x M2.5x10 metal spacers                     |
|                | 4x M2.5x12 screws                            |
|                | 4x M2.5x6 cap screws                         |
|                | 3x Servo extension cable                     |
|                | 1x Micro SD card with correct software image |

## Step 1
![](https://raw.githubusercontent.com/OPSORO/opsoro-docs/master/images/ono-electronics/RemoveBackplate.JPG) 
 
Unscrew the 4 screws holding F-5-1 to the frame and remove F-5-1.

## Step 2
![](https://raw.githubusercontent.com/OPSORO/opsoro-docs/master/images/ono-electronics/Backplate.JPG)  
Insert 4 M2.5x12 screws into F-5-1 from the textured side. Put it down on a table with smooth side facing up and the screws sticking out.

## Step 3
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/placeholder.jpg)  
Add the 2 laser-cut spacers over the screws.

## Step 4
![](https://raw.githubusercontent.com/OPSORO/opsoro-docs/master/images/ono-electronics/BackplatePie.JPG)  
Put the Raspberry Pi on top of the plastic spacers. The USB ports of the Pi should be pointing towards the text “F-5-1”. Secure the Raspberry Pi in place by screwing the 4 metal M2.5x10 spacers over the screws.

## Step 5
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/placeholder.jpg)  
Insert the MicroSD card into the Raspberry Pi. Verify that the software has been loaded onto the SD card. Insert the WiPi into one of the USB ports.

## Step 6
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/placeholder.jpg)  
Place the OnoHAT board on top of the Raspberry Pi. Be careful not to damage or bend the pins. Secure the board in place using 4 M2.5x6 cap screws. Be careful not to overtighten the screws.

## Step 7
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/placeholder.jpg)  
Place F-5-1 with the electronics attached back in the frame. Secure F-5-1 using the 4 M3x30 screws. Verify that everything is mounted correctly: the servo connectors should be pointing up, the USB ports should be pointing down.

## Step 8
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/placeholder.jpg)  
Insert the Ethernet connector. Attach the speaker cable to the speaker port (black 2-pin connector in the bottom left corner of the board, right next to the white 4-pin I2C connector). Attach the logic power supply (white 2-pin connector in the upper-right corner of the board). Attach the servo power supply (blue screw connector in the top middle part of the board). Mind the polarity of the servo power supply, red wire (+5V) should be to the left, blue wire (GND) should be to the right. The 2 sides are also labeled on the board itself. At this point we can do a first test.

## Step 9
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/placeholder.jpg)  
Attach the servos to the servo pins. Mind the polarity of the wires! The signal wire (orange) should be visible in front, the ground wire (brown) should be pointed towards the inside of the robot. If you are unsure, please ask us!

The pins are numbered 0 to 15, with 0 to the right of the robot and 15 to the left. Use the following order:
**Right eyebrow:** 0 = r_eb_inner, 1 = r_eb_outer
**Right eye:** 2 = r_e_ver, 3 = r_e_hor, 4 = r_e_lid
**Mouth:** 5 = m_l, 6 = m_mid, 7 = m_r
**Left eye:** 11 = l_e_lid, 12 = l_e_ver, 13 = l_e_hor
**Left eyebrow:** 14 = l_eb_inner, 15 = l_eb_outer

You will need 3 servo extension cables to connect the mouth, as those servo cables are too short. Try to keep all wiring tidy.

## Step 10
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/ono-electronics/10.jpg)  
You should now have something similar to this. The Sliders App and Config Editor apps can be used to tweak the zero position of all servos. At this point the robot is ready to be covered with the foam and the skin.