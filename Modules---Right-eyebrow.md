| Tools          | Components                       |
|----------------|----------------------------------|
| Hex key 2.5 mm | 1x Right eyebrow laser-cut parts |
| Cordless drill | 3x Zip-tie                       |
| 3 mm drill bit | 2x Servo TowerPro MG996R         |
| Flush cutters  | 12x M3x6 cap screw               |
| Servo tester   |                                  |
| Masking tape   |                                  |
| Pen            |                                  |

## Step 1
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/module-right-eyebrow/1.jpg)  
Assemble the frame as shown in the picture, with all labels facing outward. Note that EB1 and EB2 are not the same, the hole patterns differ. In the picture, EB2 is on the foreground and EB1 is in the background.

## Step 2
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/module-right-eyebrow/2.jpg)  
Attach the 2 servos using 8 M3x6 screws. The output shaft of the servos should be on the front side of the module.

## Step 3
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/module-right-eyebrow/3.jpg)  
Take the 1-arm servo horns of the 2 servos. Drill out the first and last hole in the horns with a 3 mm drill bit. Putting a piece of scrap wood under the horn simplifies drilling.

## Step 4
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/module-right-eyebrow/4.jpg)  
Zero the servos using a servo tester. Note the polarity of the servo connector: brown goes to -, red to +, orange to S. Connecting a servo incorrectly will destroy it.

## Step 5
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/module-right-eyebrow/5.jpg)  
Attach the servo horns to the levers using 2 M3x6 screws per lever. Depending on the brand of the servos, the hole-centers might be misaligned, then adjust with the drill the hole on the laser-cutted plate. The horn should be on top of the lever, with the text pointing out. The splined hole of the servo horn should be facing down, the smooth side should be facing up.

## Step 6
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/module-right-eyebrow/6.jpg)  
Attach the horns to the servos. EB5 should be attached to the servo on the foreground, EB6 should be attached to the servo in the background. Attach them so that ends of the levers are horizontal. Do not rotate the output shaft of the servo. The goal of this is so that when the servos are in neutral position, the levers are horizontal. This does not have to be 100% perfect, small adjustments can be done in software. Attach the horn to the servo using the screw from the servo bag.

## Step 7
![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/module-right-eyebrow/7.jpg)  
Using a bit of masking tape, label the cables. The cable of the servo in the foreground (short part, EB5) should be labeled “R_EB_OUTER”, the one in the background (longest part, EB6) “R_EB_INNER”. Zip-tie the two cables together using 3 zip-ties, making sure the wires are oriented in the same way.