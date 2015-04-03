A tentative layout for the modules connecting to our Arduinos. If there needs to be any changes, please let all team members know.

## Component requirements

| Component | Interrupt?(2 or 3) | SPI? (3 + #y pins) | PWM | Analog | Digital |
|-----------|--------------------|--------------------|-----|--------|---------|
| WiFi (CC3000) |              Y |                  y |   0 |      0 |       3 |
| Camera module (VC0706 + OV7725) | N |             y |   0 |      0 |       0 |
| Keypad (COM-08653) |         N |                  n |   0 |      0 |       7 |
| LCD       |                  N |                  n |   0 |      0 |       6 |
| RGBLED (R5050) |             N |                  n |   3 |      0 |       0 |
| DC Motor  |                  N |                  n |   1 |      0 |       1 |
| Ultrasonic Sensor (HC-SR04) | N |                 n |   0 |      0 |       2 |

Note that the RGBLED doesn't actually need PWM; it can use Digital pins just as well (Just less colour options if we use pure digital pins).

## Pin assignments for Arduinos

Console:

| Pin | Use |
|-----|-----|
| D0-1 | Serial |
| D2 | WiFi External Interrupt |
| D3 | WiFi VBAT_EN |
| D4-5 | Motor control/PWM |
| D6-7 | Ultrasonic Sensor |
| D8-10 | Slave select (SD for WiFi, WiFi, Camera) |
| D11-13 | SPI Interface |
| A0-3 | unused |
| A4-5 | Wire Interface |

Sensor:

| Pin | Use |
|-----|-----|
| D0-1 | Serial |
| D2-8 | Keypad |
| D9-11 | RGBLED |
| D12-D13 | LCD(2/6) |
| A0-A3 | LCD(4/6) |
| A4-A5 | Wire Interface |