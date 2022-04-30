# Electronics Schematic

![schematic](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/Schematics/HomeBrew%20Brewing%20Temp%20Controller%20Circuit%20Schematic.PNG)

## Power In
Cut a length of red and black wire to 200mm. Solder each one to it's respective pin on the USB B connector. As I wanted a more secure connection to the pins I made a small donor board from strip board. 
Hot glue the USB B socket into the wood.

## Circuit board soldering
Either using protoboard or a purchased PCB. Solder the circuit board components.
![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/pcbimages/2022-04-20%2018.37.13.jpg)

## Step One
Start by soldering the 4.7K resistor.
 ![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/pcbimages/2022-04-20%2019.33.19.jpg)

## Step Two
Add all the headers. OLED and relay use male headers with the wemos utalizing female headers. You can use different one's if you require. 
![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/pcbimages/2022-04-20%2019.37.30.jpg)

## Step Three
Solder the AT24c256 EEPROM board.
![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/pcbimages/2022-04-20%2019.45.26.jpg)


# High Voltage Wiring

## Step One
Cut a length of Live Wire to  55m. Strip both ends, crimp two spade connectors onto each end. Connect to the Live terminal on the IEC13 and the top right terminal of the switch. 

![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/images/2022-04-04%2019.17.30.jpg)

## Step Two
Cut a length of 65mm Neutral wire. Strip both ends and crimp a spade connector onto each end. Connect to the Neutral terminal on the IEC13 and to the top  left terminal of the switch.
![coming soon](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/images/2022-04-04%2019.23.27.jpg)

## Step Three
Cut two (2) lengths of earth cable to 51mm each. Strip both ends and add only _**ONE**_ spade connector to one end.
Now cut a 86mm piece of earth cable. Add a spade connector to only _**one**_ end. Place each wire without a spade connector into a 3-way wago connector to form a each 'harness'.
![earth-wago-harness](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/images/2022-04-04%2019.46.41.jpg)

Now connect all the earth connectors as shown.
![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/images/2022-04-04%2019.53.02.jpg)

## Step Four
Cut a 103mm neutral wire. Strip both ends and add a spade connector to _**one**_ end.
Cut a 72mm neutral wire. Strip both ends and add a spade connector to _**one**_ end.
Cut a 90mm neutral wire. Strip both ends and add a spade connector to _**one**_ end.
Now add all the end's without a spade connector into a 3-way wago connector to create a neutral harness like the earth one. Connect all neutral terminals on all the IEC connectors as shown. (One end goes into the bottom left terminal for the switch. 
![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/imagestwo/2022-04-04%2020.06.23.jpg)

## Step Five
Cut a length of live cable to 40mm. Strip both ends and crimp a spade connector onto _**one**_ end. Connect the end with the spade connector to the  bottom right terminal of the switch. Then the other end with no spade connector into a wago 3-way connector
![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/imagestwo/2022-04-04%2020.19.14.jpg)


## Step Six
Measure a 95mm length of live cable, strip both end's, one end connects to the wago connector and the other to com2 of the relay.
65mm, connect to com1 on the relay and to wago.
180mm, K1 (com1), conect to NO (normally open), spade other end and connect.
150mm, K2 (com2) - No. spade other end and connect.

95mm

![](https://github.com/lgcproductions/Image-Storage/blob/main/HomeBrew-Brewing-Temp-Controller/imagestwo/2022-04-04%2021.14.57.jpg)

