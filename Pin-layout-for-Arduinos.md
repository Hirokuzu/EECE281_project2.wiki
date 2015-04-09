April 8, 2015 - ALL PINS REASSIGNED DUE TO MEMORY REQUIREMENTS OF ALL OUR LIBRARIES.

Communication between Arduinos is now required. All pins (besides pin 0 and 1) have been accounted for.

## Component requirements

| Component | Interrupt?(2 or 3) | SPI? (3 + #y pins) | PWM | Analog | Digital |
|-----------|--------------------|--------------------|-----|--------|---------|
| WiFi (CC3000) |              Y |                  y |   0 |      0 |       4 |
| Camera module (VC0706 + OV7725) | N |             y |   0 |      0 |       0 |
| Keypad (COM-08653) |         N |                  n |   0 |      0 |       7 |
| LCD       |                  N |                  n |   0 |      0 |       6 |
| RGBLED (R5050) |             N |                  n |   3 |      0 |       0 |
| DC Motor  |                  N |                  n |   1 |      0 |       1 |
| Ultrasonic Sensor (HC-SR04) | N |                 n |   0 |      0 |       2 |

Note that the RGBLED doesn't actually need PWM; it can use Digital pins just as well (Just less colour options if we use pure digital pins).

## Pin assignments for Arduinos

Master:

| Pin | Use |
|-----|-----|
| D0-1 | Serial |
| D2 | Door |
| D3 | IRQ |
| D4 | SD |
| D5 | VBAT_EN |
| D6-8 | Keypad Columns |
| D9 | Arduino 2 |
| D10 | CC3000 |
| D11-13 | SPI Interface |
| A0-1 | Ultrasonic |
| A2-5 | Keypad rows |

Slave:

| Pin | Use |
|-----|-----|
| D0-1 | Serial |
| D2 | RX |
| D3 | R_LED |
| D4-5 | Motor |
| D6 | G_LED |
| D7 | TX |
| D8 | Piezo |
| D9 | B_LED |
| D10 | Slave Select |
| D11-D13 | SPI |
| A0-A5 | LCD |