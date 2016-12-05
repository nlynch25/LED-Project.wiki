## Project Objective
Making an LED light up is one of the simplest projects you can complete that makes your Pi do something in the outside world. One of the things that separate the Raspberry Pi from other Single Board Computers is its ability to utilize General Purpose Input/Output pins. These pins allow the Pi to control external devices.

## Components Needed
* 	Raspberry Pi
* 	T-Cobbler
* 	Breadboard 
* 	LED Light/Resistor

## Setup Procedure

* 	The cobbler takes care of the need to connect the Raspberry Pi to the breadboard. 
* 	Looking at the LED, the longer leg is the anode, which is always connected to the positive supply of the circuit. 
* 	The shorter leg, the cathode, is connected to the negative side of the circuit(ground).
* 	A resistor must be used to prevent the LED’s from drawing a stronger current than the Raspberry Pi allows. 
* 	Jumper Wires are used on the breadboard, with the pointed end going into the breadboard, and the open end in the Raspberry Pi’s GPIO pin.
* 	Use one of the jumper wires to connect a ground pin to the rail(blue). The female end goes on the Pi, the male goes into a hole on the breadboard.
* 	Connect resistor to the same row on the breadboard to a column on the breadboard.
* 	Push LED legs into breadboard, with the long leg on the right
* 	Complete the circuit by connecting another Pin on the GPIO to the long leg of the LED.
* 	Turn on Pi and enter terminal window. Create new text file “LED.py” by typing “nano LED.py”

* Type in the following code: 
  
1.                      import RPi.GPIO as GPIO 
1. 			import time
1.  			GPIO.setmode(GPIO.BCM)
1.  			GPIO.setwarnings(False)
1.  			GPIO.setup(18,GPIO.OUT)
1.  			print "LED on"
1.  			GPIO.output(18,GPIO.HIGH)
1.  			time.sleep(1)
1.  			print "LED off"


* 	Save and exit text editor, and run code by typing: 
* “sudo python LED.py”  You will see the LED turn on.

## Summary / FAQ
LED’s are a very useful, inexpensive, and efficient method of light production. Caution must be taken when using them however, due to LED’s tendency to draw large currents-which is not ideal for raspberry pi’s providing the power. A series resistor should always be used with an LED, limiting the amount of current flowing through. 
