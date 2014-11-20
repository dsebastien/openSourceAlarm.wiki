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
* detectors/sensors configuration (e.g., set names, ...)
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

## Alarm system VS home security system
* an alarm would alert you if the garage door opens while alarm is on
* a home security system would alert you..
  * if you leave home and the garage door is still opened after X minutes (whether the alarm is on or not)
  * in case of fire danger
  * in case of power outage (also true for the alarm)
  * ..
