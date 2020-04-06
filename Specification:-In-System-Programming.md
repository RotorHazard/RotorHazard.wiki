This specification provides for hardware-based flashing of node code by disabling serial communications and standardizing connections to Arduino RESET pins. It is used only for GPIO-based nodes.

## Current specification (1.1)

* Each Arduino's D9 pin is permanently tied to ground
* Node pairs (1/2, 3/4, 5/6, 7/8) each connect Arduino pin D12 to the paired node's reset line
* GPIO 17 (Raspberry Pi header pin 11) is connected to all nodes' reset lines, each with a normally-open jumper in line near the Arduino
* For timers with an odd number of nodes, the jumper is closed on the last node (the one without a mate in the pairing)

Roughly diagrammed, the spec looks like this:<br />
![image](https://user-images.githubusercontent.com/7169527/76542572-92727e80-645b-11ea-890d-a153c5af8e2d.png)