# Electronics Schematic

![schematic](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/Schematics/HomeBrew%20Brewing%20Temp%20Controller%20Circuit%20Schematic.PNG)

Cut a length of red and black wire to 200mm. Solder each one to it's respective pin on the USB B connector. As I wanted a more secure connection to the pins I made a small donor board from strip board. 
Hot glue the USB B socket into the wood.

Circuit board soldering

1.  4.7K resistor
2. solder all headers (male OLED and Relay. Female for wemos)
3. Solder the AT24C256 eprom board


# High Voltage Wiring

Measure a 55m piece of Live wire, strip both ends and crimp two spade connectors onto it. Connect to the Live terminal on the IEC13 and the top right terminal on the switch. 

![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/images/2022-04-04%2019.17.30.jpg)


Measure a 65mm piece of Neutral wire, strip both ends and crimp two spade connectors onto it. Connect the top left terminal of the switch to the Neutral terminal on the IEC13.

Measure a 51mm piece if earth cable, strip both ends and add a spade connector to only one end. Do this twice, the end with no spade connection place into the Wago connector.
cut a 86mm piece, spade one end, other end into the wago connector. now hook up all earth terminals.

103mm neutral wire, add a spade connector to one end and the other end into a wago connector. Measure a 72mm neutral wire, spade one end and the other intio the wago connector
90mm neutral, spade one end, other end into the wago connector, then connect the end with the spade connector to the bottom left terminal on the switch. 


cut a length of live cable 40mm and crimp a spade connector onto one end and connect to the bottom right terminal of the switch. The other into a wago 3way connector

Measure a 95mm length of live cable, strip both end's, one end connects to the wago connector and the other to com2 of the relay.
65mm, connect to com1 on the relay and to wago.
180mm, K1 (com1), conect to NO (normally open), spade other end and connect.
150mm, K2 (com2) - No. spade other end and connect.

95mm

