# Steps to Control the Car through your mind.

1. Upload the Code[1].

2. Connect as Shown[2].

3. Power On the Car, Headset & Arduino.

References:

[1] [Headset-Car-Drive](https://github.com/Thought-Controlled-Machine/TCM-REP/blob/master/Headset-Car-Drive.ino)

[2] Connections 

The connections mostly remain the same as the previous step. We split the same LED array into two parts (Green LED1 - Yellow LED2 is the attention level indicator and rest 5 are status LEDs). Apart from the previous connection, add these connections:
    
    LED1 (+) - ARDUINO (2)        //Poor Signal Indicator

    LED2 (+) - ARDUINO (13)        //Eye Blink Indicator

    LED1 (-) - ARDUINO (GND)

    LED2 (-) - ARDUINO (GND)
    
    FORWARD  - ARDUINO (7)

    REVERSE  - ARDUINO (6)

    LEFT     - ARDUINO (5)
   
    RIGHT    - ARDUINO (4)





