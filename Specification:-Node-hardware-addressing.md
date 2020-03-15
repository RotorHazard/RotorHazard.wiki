This specification provides for hardware-directed assignment of I2C addresses to individual nodes. 

Nodes with an explicit NODE_NUMBER define must respect the provided assignment. Nodes with NODE_NUMBER set to 0 should use hardware addressing.

The current (2.0) and legacy (1.0) specifications do not conflict. Implementations may elect to fall back to the legacy specification if any of D5-D8 are tied to ground on startup. New hardware must not be developed using the legacy specification.

## Current specification (2.0)

Hardware selection is based on grounding of pins D2 through D4.

Node address defaults to 0 (Node number 1) and is modified as follows:<br />
+1 if D2 grounded<br />
+2 if D3 grounded<br />
+4 if D4 grounded

Pin D5 is reserved for future expansion, in the event that RH expands to support 16 nodes.

## Legacy specification (1.0)

This specification is **deprecated**. New hardware must not be built to this specification.

Hardware selection is based on grounding of pins D4 through D8.

Ground the following pins to each node:<br />
Node 1: D5<br />
Node 2: D6<br />
Node 3: D7<br />
Node 4: D8<br />
Node 5: D5 and D4<br />
Node 6: D6 and D4<br />
Node 7: D7 and D4<br />
Node 8: D8 and D4