# BLE RGB SufferBar
![image](https://user-images.githubusercontent.com/111562616/190843557-9bde5a7b-2b1b-46d3-9a25-f9843ac61191.png)

## What is this?
Arduino controlled RGB LED light bar that lights up, changes color and increases in lenght based on BLE connected Heart rate.
* Colour = HR Zones
* Bar lenght = HRM reading (measured HR)

# System Diagram
![image](https://user-images.githubusercontent.com/111562616/190841778-f53f9300-9998-4230-856a-1f9e4b53d0df.png)


## Supported HRM's
* https://www.garmin.com/en-US/p/649059
* https://www.decathlon.sg/p/running-heart-rate-monitor-kalenji-hrm-belt-ble-ant-black-kalenji-8334795.html
* Provided BLE remote service UUID("0000180d-0000-1000-8000-00805f9b34fb") and characteristic of the remote service UUID (0x2A37)is available on the BLE GATT Server.
* https://play.google.com/store/apps/details?id=no.nordicsemi.android.nrftoolbox&hl=en can be used to check if service is available.

## Suported RGB Strips
Most 5v addressable WS2812 (3 pin - Power, signal, Ground) will work, but the following has been tested to work.
* https://www.amazon.com/ALITOVE-Addressable-WS2812B-Polychrome-Motherboard/dp/B07PDPHC93/ref=sr_1_8?crid=2DMD3XL1Y2S06

## Controller Parts List
* Chipset ESP32-WROOM-DA Module or Firebeetle-ESP32 - https://wiki.dfrobot.com/Beetle_ESP32_SKU_DFR0575
* 3 Pin JST SM Male Female Plug LED Connector Cable 15cm 20awg Wire - https://www.amazon.com/BTF-LIGHTING-Connectors-WS2812B-WS2811-WS2812/dp/B01DC0KIT2
* I2C OLED-128x64 Display - https://www.dfrobot.com/product-1576.html
* USB 2.0 Type-C Connector Breakout Board (main power Supply) -  https://www.pololu.com/product/2585 

## Light Bar 
Printing a light bar is not always practical so we managed to find a good & cheap alternative that can be repurposed.
https://www.lighting.philips.com.sg/consumer/p/linea-wall-light/310913166.
The 1 meter bar can be cut in 500mm lenghts and is perfect for running a bar on both sides of a 42 Inch display. 

 


# Functional Specifications

## Power Supply
Power supply is via USB 2.0 Type-C Connector Breakout Board. It is reversible allowing either end of a cable to be plugged into a receptacle with either side up, and it can support negotiation of increased power (up to 20 V and 5 A) and alternate uses of the USB interface wires.
The Breakout board makes it easy to mount and scrrew down and it has a Step 3D model files available for easy enclosure design.  https://www.pololu.com/file/0J1566/usb-2_0-type-c-connector-breakout-board-usb07a.step
This carrier board pulls the CC1 and CC2 pins to GND through 5.11 kΩ termination resistors, making the port a Sink and a UFP by default 
100 LED's roughly draw 100mA from the USB. The design has been tested with up to 140 LED (2 strips of 70 LED)

## OLED Display
Basic statisics is displayed I2C OLED-128x64 monochrome Display.
![image](https://user-images.githubusercontent.com/111562616/190846153-959802b3-cb55-4cfe-a29b-631b8da3eb4c.png)

## RGB LED strip
WS2812B strip has three soldering pads at both ends. You can solder header pins, wires, or three-pin connectors at those soldering pads. At the starting of the strip, it has VCC, Ground, and Din pins, and at the end of the strip, it has VCC, Ground, and Dout pins.
https://www.circuitgeeks.com/ws2812b-addressable-rgb-led-strip-with-arduino/

![image](https://user-images.githubusercontent.com/111562616/190845136-bae810da-2f2e-4d53-9c7d-d04f68076f98.png)


## Bar Metrix and Logic
![image](https://user-images.githubusercontent.com/111562616/190845029-2e5c1334-60f4-430c-b948-57f555c3b4b3.png)



***

# Usefull Links
* https://www.circuitgeeks.com/oled-display-arduino/
* https://wiki.dfrobot.com/Gravity__I2C_OLED-2864_Display
* https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend/heartratemonitor

