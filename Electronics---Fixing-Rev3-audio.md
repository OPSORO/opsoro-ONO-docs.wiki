![](https://raw.githubusercontent.com/cesarvandevelde/opsoro-docs/master/images/ono-electronics/OnoHAT_rev3_bodge.jpg)

There is an error in the PCB design of OnoHAT rev3 which causes the speaker's audio output to be very quiet and noisy. The cause of this issue was traced to a small layout error. Here's how to fix it:

1. Desolder the ferrite beads L2 and L3.
2. Resolder them so that they're standing vertically on the pads closest to the output (see picture).
3. Solder 2 jumper wires from bootstrap caps to the ferrite beads. The top of L2 needs to be connected to the left side of C29. The top of L3 needs to be connected to the right side of C30 (see picture).
4. Desolder the jumper wires on the pads of C17 and C18. Replace them with 2 220pF 0603 ceramic capacitors.
5. Desolder power limit resistor R21, replace with a 1k3 ohm 0603 resistor.