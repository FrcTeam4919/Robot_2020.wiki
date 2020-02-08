# PWM
| PWM           | Functions (what for) | motor controller type | Motor type             | Current                   |
|---------------|----------------------|-----------------------|------------------------|---------------------------|
| 0 (off 1PWM)  | right drive train RDRV1   | Victor SPX            | CIM                    | 131A (337W) 28.083 40A    |
| 0 (off 1 PWM) | right drive train RDRV2   | Victor SPX            | CIM                    | 131A (337W) 28.083 40A    |
| 1 (off 1 PWM) | left drive train  LDRV1   | Victor SPX            | CIM                    | 131 (337W) 28.083  40A    |
| 1 (off 1 PWM) | left drive train  LDRV2   | Victor SPX            | CIM                    | 131A (337W) 28.083 40A    |
| 2             | winch             WNCH   | Victor SPX            | AndyMark Red line 1x   |          40A              |
| 3             | tower arm         TWR    | Victor SPX            | ?                      |           20A             |
| 4             | color wheel       CLR    | Victor SPX            | Bane Bots 775Pro 64:1  | 134A (347W) 28.9166667 40A|
| 5 (off 1 PWM) | shooter           SHO1   | Victor SPX            | CIM                    | 131A (337W) 28.083 40A    |
| 5 (off 1 PWM) | shooter           SHO2   | Victor SPX            | CIM                    |   40A                     |
| 6             | ball catcher      BALL   |      Talon SR         | PGM 1x                 |   20A fuse                |
| 7             | conveyor belt     BLT1   |      Talon SR         |                        |     20A                   |
| 8             | conveyor belt 2   BLT2   |      Talon SR         |                        |        20A                |
| 9             |                         |                       |                        |                           |
| 10            |                      |                       |                        |                           |
 
# Pneumatics
| PCM | Function (what for) | Solenoid Type | Cylinder Size | Pressure | Volume |
|-----|---------------------|---------------|---------------|----------|--------|
| 0   | Gear shiftier       | 12V, double   |  0.5"         | 40       |        |
| 1   | deploy ball catcher | 12V, double   |               | 60       |        |
| 2   | deploy ball catcher | 12V, double   |               | 60       |        |
| 3   |                     |               |               |          |        |
| 4   |                     |               |               |          |        |
| 5   |                     |               |               |          |        |
| 6   |                     |               |               |          |        |

# Control System Components List
| Compoent        | Weight | Length   | Width    | Height           | Bolt Size                  |
|-----------------|--------|----------|----------|------------------|----------------------------|
| Robo Rio        |        | 6 5/8 in | 6 1/8 in | 2 in w/ plate    | #6 1/2 in pan heads        |
| PDP             |        | 8 in     | 5 in     | 2 in w/ breakers | #6 3/4 in                  |
| Radio           |        | 2 3/4 in | 3 3/4 in | 1 1/4 in         |                            |
| VRM             |        | 2 in     | 2 1/2 in | 1 in             | #6 3/4 in                  |
| PCM             |        | 2 1/4 in | 2 3/4 in | 1 in             | #6 3/4 in                  |
| RSL (light)     |        | 1 1/2 in | 1 in     | 3 1/4 in         | angle bracket w/ #8 3/4 in |
| Circuit Breaker |        | 2 in     | 3 in     | 2 in             | #10 1 in                   |
| Battery         |        | 7 in     | 2 7/8 in | 6 1/2 in         | N/A                        |
| Compressor      |        | 6 in     | 2 in     | 6 7/8 in         |                            |
| Color Sensor    |        | 1 3/4 in | 5/8 in   | 5/8 in           |                            |