The WiFi Shield utilizes a RN171 wifi module to provide your Arduino/Crowduino with serial Ethernet's function and adds storage to your arduino project.It features an independent antenna which can cover a wider range and transmit stronger signals.With supports for common TCP,UDP and FTP communication protocols,this WiFi Shield can meet needs of most wireless network projects,like smart home networks,robot controls or personal weather station,etc.We prepared an easy and convenient command set for this shield so that you can use neat and concise code to run the function.If you use the WiFi function,it takes two pins to hook your device up to 802.11b/g wireless network.If you use the storage,it takes SPI and a select pin to access to the SD.
Click to purchase:[http://www.elecrow.com/catalogsearch/result/?q=ACS17101S](1)

Features:
Arduino, Crowduino, Seeeduino, Arduino Mega and Crowduino Mega compatible
Host Data Rate up to 1 Mbps for UART, 2 Mbps over SPI slave
UART serial port of RN171 on the Shield can be connected to Arduino by jumpers
SPI pin of RN171 is just breakout
Support SD card 2GB and 4GB.
Secure WiFi authentication WEP-128, WPA-PSK (TKIP), WPA2-PSK (AES)
Built-in networking applications: DHCP client, DNS client, ARP, ICMP ping, FTP, TELNET, HTTP, UDP, TC.

Specification
Min voltage:3.3v;Max voltage:5.5v.
Min current:25mA;Max current:500mA.
Transmit power:0-10dbm.
Frequency:2402-2480MHz.
Network rate:1-11Mbps for 802.11b/6-45Mbps for 802.11g. 
Supported Card Type:SD card(<=2G); Micro SD card(<=2G).

Interface:

![1](https://www.elecrow.com/wiki/images/thumb/6/6a/Wifi_shield_interface.png/600px-Wifi_shield_interface.png)

Usage:
hardware installation
Assemble these parts together like the picture below,and mount the shield onto your Arduino/Crowduino.

![2](https://www.elecrow.com/wiki/images/thumb/0/01/Assemble_wifi.jpg/600px-Assemble_wifi.jpg)

Software Programming
First you have to make sure that Arduino1.0 has already been installed on your computer.

![3](https://www.elecrow.com/wiki/images/5/57/Tb2.jpg)

Download the wifishield library here [http://www.elecrow.com/wiki/images/b/b8/WifiShield.zip](2) and unzip it into the libraries file of Arduino via this path: ..\arduino-1.0\libraries
Open a new sketch in Arduino-1.0, then copy the following code to your sketch.

#include "Wifly.h"

#include <SoftwareSerial.h>

WiflyClass Wifly(2,3);

void setup()
{
  
Serial.begin(9600);//use the hardware serial to communicate with the PC
  
Wifly.init();//Initialize the wifishield
  
Wifly.setConfig("SSID","PASSWORD");//here to set the ssid and password of the Router
 
 Wifly.join("SSID");
 
 Wifly.checkAssociated();
 
 while(!Wifly.connect("192.168.1.164","90"));//connect the remote service
  
Wifly.writeToSocket("Connected!");
}
void loop()
{
  if(Wifly.canReadFromSocket())
  {
    Serial.print(Wifly.readFromSocket());
  }
  if(Serial.available())
  {
    Wifly.print((char)Serial.read());
  }
}

You need to do some modifications on this sketch according to your specific configuration.



