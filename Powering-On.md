## Initial Setup:
When connecting FILIF to power for the first time the goal is to establish communications between the GSE named HCHO and the FILIF "Flight" computer . The following is adapted from Norton's Formaldehyde Field Network Configuration instructions.
1. Setup Chrome Remote Desktop on the HCHO GSE - It might just come up online. 
* If not: Go to Chrome Remote Desktop 
* Select 'Access my computer'
* Log in as keutschgroupharvard
2. Does HCHO GSE show up as being online? 
* If not: Scroll down to 'This device' and follow instructions
3. Setup keyboard and display to discover CH2O FILIF IP address
* Connect HDMI cable to the external monitor
* Connect the keyboard to the Meerstetter USB port - Remember to plug the Meerstetter back in once you're done!
* Connect the Ethernet to the container network
4. Ensure that the pump and UPS (uninterruptible power supply) are on separate circuits
5. Turn on the UPS. Let it cycle on. Verify that the red LED on the back of the UPS is **not** lit

NOTE: The UPS will sound an alarm because the battery is dead. Do your best to ignore this. After many excruciating hours it will shut off.

6. Turn on the Auxiliary Electronics Box (Aux Box) - switch located on the back - This will power on CH2O FILIF.

NOTE: The computer can take several minutes to boot, so be REALLY patient.

7. Now you are ready to login and find the CH2O IP address following the remainder of Norton's configuration instructions

Powering Up the FILIF Instrument & Laser Systerm:
1. Ensure that the pump and UPS (uninterruptible power supply) are on separate circuits
2. Turn on the UPS. Let it cycle on. Verify that the red LED on the back of the UPS is **not** lit
NOTE: The UPS will sound an alarm because the battery is dead. Do you best to ignore this. After many excruciating hours it will shut off.
3. Turn on the Auxiliary Electronics Box (Aux Box) - switch located on the back - This will power on CH2O FILIF
NOTE: The computer can take several minutes to boot, so be REALLY patient.
4. Turn on the 12 V Power Supply - this powers the Thorlabs Laser Controller. Verify that it is set at 12 V.
5. Turn on the Tholabs Laser Controller - switch located on the back
6. When ready to turn the laser on, use the touch screen on the front of the controller to turn on the laser TEC and laser

![Laser Controller](https://github.com/nthallen/keutsch-hcho/assets/40208639/942578ba-a72c-4112-ac92-c718b87aa10a)

7. Turn on the Fiber Amp with the key switch - verify the current is set at 1000.0 mA
8. Enable the Fiber Amp

![Fiber Amp](https://github.com/nthallen/keutsch-hcho/assets/40208639/13b743c3-9523-4cbd-92cf-9780cfb3cce3)

The Meerstetter TECs controlling the crystal temperatures in the Bulk Mixer come on with the UPS. Verify that the Meerstetter USB cable is plugged in to the AuxBox.

Once the Fiber Amp is enabled 353 nm light will be evident. 

NOTE: It's recommended that the cover be ON during this process. Only take the cover off if the laser does not appear to be working!

![353 nm](https://github.com/nthallen/keutsch-hcho/assets/40208639/4d39e81b-c4a0-445a-9711-bd5a797eef88)


Proceed to [Operating Instructions](https://github.com/nthallen/keutsch-hcho/wiki/Operating-Instructions)