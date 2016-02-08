### Steps to configure HC05 to connect to NeuroSky Mindwave Mobile & Check Data Transfer:

1. Upload Code[1]
2. Connect as shown below[2].
3. Power on HC05 in Command Mode by pressing the button on HC05 while switching on the Arduino.
4. Open TeraTerm and select COM port on which Arduino is Connected via USB.
5. Go to SetUp->Terminal and set:

	Local Echo 	: On

	Receive		: CR+LF

	Transmit	: CR+LF

6. Enter the commands given[3], you may have to try multiple times until OK is returned for each command except AT+INQM.
   (After executing AT+INQM close terminal and go to step 3, if any other commands are left to execute, otherwise proceed.)
7. Remove the existing connections.
8. Upload Code[4].
9. Connect as shown on link[5].
   (Arduino-Mindwave Data Transfer on LED Array).
10. Power On your Headset & Arduino.

References:

[1] [Arduino-HC05-Config-Using-AT](https://github.com/Thought-Controlled-Machine/TCM-REP/blob/master/AMK_Arduino-HC05-Config-Using-AT.ino)

[2] Connections:

	HC05 (VCC)	- ARDUINO (5V)

	HC05 (GND)	- ARDUINO (GND)

	HC05 (RX)	- ARDUINO (11)

	HC05 (TX)	- ARDUINO (10)

	HC05 (EV)	- ARDUINO (09)

[3] Commands Used:

	AT							|	Returns OK on succesfull connection

	AT+UART=57600,0,0					|	Sets the baud rate used by headset

	AT+ROLE=1						|	Works as Master

	AT+PSWD=0000						|	Sets PassCode as 0000

	AT+CMODE=0						|	Works in Auto-Connect Mode

	AT+CLASS=0							

	AT+INQM=1,9,48						

	AT+IAC=9E8B33						

	AT+BIND=2068,9D,A85004					|	Binds to Unique-Id of Headset

[4] [Headset-Arduino-Data-Transfer-LEDArray](https://github.com/Thought-Controlled-Machine/TCM-REP/blob/master/AMK_Headset-Arduino-Data-Transfer-LEDArray.ino)	

[5] [http://developer.neurosky.com/docs/doku.php?id=mindwave_mobile_and_arduino](http://developer.neurosky.com/docs/doku.php?id=mindwave_mobile_and_arduino)

[6] [https://www.pantechsolutions.net/interfacing-mindwave-mobile-with-arduino](https://www.pantechsolutions.net/interfacing-mindwave-mobile-with-arduino)