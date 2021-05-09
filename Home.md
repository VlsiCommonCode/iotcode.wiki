# Welcome to the iotcode wiki!
## Capture sensor data on Blynk app
https://www.viralsciencecreativity.com/post/iot-smart-plant-monitoring-system
followed instruction above and code is pretty straight forward 

## **capture sensor data and update googlesheet**
followed below page (very nicely captured)
http://embedded-lab.com/blog/post-data-google-sheets-using-esp8266/
some hacks mainly due to MAC :)
1. serial port is not available directly have tried in Mac book pro and then M1
> > Download drivers for serial port and install them /dev/cu/bluetooth port will be available
> > https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers
2.Https library available won't work (may be outdated code) hence used WiFiClientSecure (again got hint from internet) that piece of code able to create https connection quite smoothly

// Use WiFiClientSecure class to create TLS connection
`BearSSL::WiFiClientSecure client;`
3. Error seen during implementation

 
## 3. Capturing load cell data
https://how2electronics.com/iot-weighing-scale-hx711-load-cell-esp8266/
creating load balance
https://tacunasystems.com/knowledge-base/how-to-build-digital-weighing-scale/