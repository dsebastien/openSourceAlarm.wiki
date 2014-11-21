# Almex's ideas
## Low-cost security camera 
* made with _Raspberry Pi_ 
* and its NoIR camera
* [Pi-Pan](http://www.openelectrons.com/index.php?module=pagemaster&PAGE_user_op=view_page&PAGE_id=15) for pan and tilt
* 

# Seb's ideas
## Web UI to manage the system's configuration
* initial system setup
* secret code(s) update
* detectors/sensors configuration (e.g., zones, detector names, ...)
* alerts configuration (e.g., alert if ..)
* timing (e.g., trigger alarm after x)
* notifications per alert
* restart the system
* perform a system check (e.g., batteries status ...)
* open/close the garage door
* HTTPS

## Restful API
* expose all system features
* allow development of different clients (e.g., Web, Android, ..)

## Architecture
* plugin system
* configurable notification system
  * different types: mail, sms, ...

## Hardware
* Beaglebone, RPi or similar for the main system
* Low consumption alternative for the system endpoints (e.g., to control sensors and communicate with the main system)

## Wired vs Wireless and power consumption
* Sensors/detectors 
  * will have to be connected directly to some sort of controller, pulling their state
  * could be wired to a low-cost/low-consumption "controller" board (e.g., based on ATMEL whatever, prototyped using Arduino)
  * the controller board managing a set of sensors/detectors could be powered using a set of AAA batteries
  * gathering sensors/detectors state could be done using radio communications
    * Zigbee: http://en.wikipedia.org/wiki/ZigBee
	  * Xbee: http://en.wikipedia.org/wiki/XBee (now supports http://en.wikipedia.org/wiki/IEEE_802.15.4)
	  * Links: 
	    * http://www.instructables.com/id/Wireless-communication-Arduino-RF/
	    * http://fritzing.org/projects/arduino-radio-frequency-modules
	    * prototyping using: http://arduino.cc/en/Main/ArduinoWirelessShield
	    * http://www.digi.com/products/wireless-wired-embedded-solutions/zigbee-rf-modules/zigbee-mesh-module/xbee-zb-module
		* https://www.sparkfun.com/pages/xbee_guide
	* push vs pull? polling and frequency?
	
## Alarm system VS home security system
* an alarm would alert you if the garage door opens while alarm is on
* a home security system would alert you..
  * if you leave home and the garage door is still opened after X minutes (whether the alarm is on or not)
  * in case of fire danger
  * in case of power outage (also true for the alarm)
  * ..

# Laurent's ideas
Concernant la plateforme, moi ce que je ferais, c’est partir sur une board qui intègre à la fois un système linux embarqué et un arduino ou compatible à coté. Ca permet d’utiliser l’arduino pour interfacer l’alarme avec le monde extérieur (nombre de « zones » minimales à définir) via des entrées optocouplées évidemment…

La partie linux embarqué serait alors responsable de la communication au niveau IP, avec pourquoi pas une interface web, envoyer un mail etc.. bref de programmer une intelligence un peu plus complexe que ce que permettra l’arduino…
Reste à définir si l’éventuel modem GSM/GPRS et/ou la sirène est geré par l’arduino ou pas.

La seule chose qui manque donc c’est un shield qui contiendra des borniers à vis pour faciliter le raccordement au capteurs et/ou sorties style alarme et des optocoupleurs pour protéger l’alarme contre les surtensions, les court jus, … En bref l’impitoyable monde extérieur ;-)

Sinon premier step, définir les features minimales et celles « ce serait vraiment cool d’avoir ça ».

Exemple de plateformes :

http://www.seeedstudio.com/depot/Intel-Edison-for-Arduino-Preorder-p-2149.html?cPath=6_7
http://www.seeedstudio.com/depot/86Duino-One-an-embedded-platform-based-on-Vortex86EX-SoC-p-1846.html?cPath=6_7


Celui là est vraiment pas mal :
http://www.seeedstudio.com/depot/86Duino-EduCake-an-allinone-embedded-platform-based-on-Vortex86EX-SoC-p-1845.html?cPath=6_7
