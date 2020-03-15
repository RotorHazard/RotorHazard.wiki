This specification provides for hardware-based flashing of node code via connections to Arduino RESET pins.

## Current specification (1.0)

* GPIO 17 (Raspberry Pi header pin 11) is connected to all nodes' reset lines, each with a normally-open jumper in line near the Arduino
* Only one jumper is allowed to be closed at a time
* Node pairs (1/2, 3/4, 5/6, 7/8) each connect Arduino pin D12 to the paired node's reset line
* On a PCB, the jumpers should be standard header pins and not solder bridges.
* For timers with an odd number of nodes, the jumper is left in place on the last node (the one without a mate in the pairing)

Roughly diagrammed, the spec looks like this:<br />
![image](https://user-images.githubusercontent.com/7169527/76542572-92727e80-645b-11ea-890d-a153c5af8e2d.png)