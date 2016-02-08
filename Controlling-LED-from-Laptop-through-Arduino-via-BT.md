###  Steps to connect Arduino to Laptop using HC05 and controlling a LED:

1. Upload Code[1].	
2. Connect as shown below[2].
3. Power On.
4. Pair HC05 using passcode 1234 from your "Add a Bluetooth Device" settings page.
5. Find the outgoing COM Port for HC05 by going to "Advanced Bluetooth Settings->COM Ports".
6. Open TeraTerm and select the above COM Port.
7. Press 1 to TURN ON the LED and 0 to TURN OFF the LED.

References:

[1] [Arduino-Laptop-Via-BT-LED](https://github.com/Thought-Controlled-Machine/TCM-REP/blob/master/AMK_Arduino-Laptop-Via-BT-LED.ino)

[2] Connections:

	HC05 (RX) 	- ARDUINO (11)

	HC05 (TX) 	- ARDUINO (10)

	HC05 (VCC)	- ARDUINO (5V)

	HC05 (GND)	- ARDUINO (GND)

	ARDUINO (13)	- LED (+ve)

	LED (-ve)	- RESISTOR (75 ohms)

	RESISTOR 	- ARDUINO (GND)
