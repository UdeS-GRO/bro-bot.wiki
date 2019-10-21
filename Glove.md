# Purpose
Inspired by multiple Youtube [videos](https://www.youtube.com/watch?v=uEd2B7fS8Eg) where robots are controlled via an electronic glove, we decided to implement one of those open source project to control the hand of our robot.

We think that wearing a glove to control the hand of the robot will simplify the teaching when it comes to handle some strange object. 


## List of materials
We bought materials listed in the video description of the video presented in the **purpose** section. 

1x 9V battery 

1x Arduino Board (Nano) - [Bangood](https://www.banggood.com/3Pcs-ATmega328P-Arduino-Compatible-Nano-V3-Improved-Version-No-Cable-p-1047429.html?utm_campaign=7858775_1047429&utm_content=1087&p=CS120478587752016125&cur_warehouse=CN)

2x nRF24L01 + Transceiver - [Bangood](https://www.banggood.com/3Pcs-NRF24L01-SI24R1-2_4G-Wireless-Power-Enhanced-Communication-Receiver-Module-p-1057155.html?rmmds=search&cur_warehouse=CN)

2x nRF24L01 adapter + - [Bangood](https://www.banggood.com/2Pcs-Socket-Adapter-Plate-For-8Pin-NRF24L01-Wireless-Module-p-943160.html?rmmds=search&cur_warehouse=CN)

1x to 3x Flex sensor 1 x 3 inches - [Adafruit](https://www.adafruit.com/product/1070)

1x 60k resistor

1x 18650 support de batterie - [Bangood]()

1x 9V battery connector - [Bangood](https://www.banggood.com/5Pcs-150mm-Black-PP3-9V-Battery-Clip-Snap-On-Connector-Lead-Cable-p-949544.html?utm_campaign=7858775_949544&utm_content=1087&p=CS120478587752016125&cur_warehouse=CN)

1x Mini bread-board - [Banggood](https://www.banggood.com/4Pcs-SYB-170-Mini-Solderless-Prototype-Breadboard-170-Points-For-Arduino-Shield-p-1094152.html?utm_design=41&utm_source=emarsys&utm_medium=Shipoutinform171129&utm_campaign=trigger-emarsys&utm_content=Winna&sc_src=email_2671705&sc_eh=40b1e3e1644046ce1&sc_llid=10091809&sc_lid=104858042&sc_uid=IkTi0IOPyi&cur_warehouse=CN)

1x Glove- [Banggood](https://www.banggood.com/Tactical-Military-Motorcycle-Bicycle-Airsoft-Hunting-Full-Finger-Gloves-For-Scoyco-MC12-CAMTOA-p-1034812.html?utm_design=41&utm_source=emarsys&utm_medium=Shipoutinform171129&utm_campaign=trigger-emarsys&utm_content=Winna&sc_src=email_2671705&sc_eh=40b1e3e1644046ce1&sc_llid=10086508&sc_lid=104858042&sc_uid=IkTi0IOPyi&ID=46724&cur_warehouse=CN)

If you want to use flex protoboard instead of 2 mini bread-board:
1x Proto - Half-sized Breadboard Flex-PCB - [Adafruit](https://www.adafruit.com/product/1518)

If you want to build your own flex sensor:
1x Pressure-Sensitive Conductive Sheet - [Adafruit](https://www.adafruit.com/product/1361)


You will also need a mini USB cable to program the Arduino. If you don't have one, you can buy one on [Amazon](https://www.amazon.com/UGREEN-Charging-Controller-Players-Receiver/dp/B00P0GI68M/ref=sr_1_1_sspa?keywords=mini+usb&qid=1551643547&s=electronics&sr=1-1-spons&psc=1).

## Flex sensor
Flex sensors can cost up to 12$ for 2.2", which is pretty expensive for this homemade project. Instead, with a piezoresitive material (it means that its resistance change if it's bended), such as velostat, it's possible to make a homemade flex sensor. The flex sensors are based on the design of Will Donaldson - [instructables](https://www.instructables.com/id/Flex-Sensor-Glove/). Follow the instruction to create the flex sensor and implement the coding part. 

## Connect everything!
At first we follow the guide of [How to Mechatronics](https://howtomechatronics.com/tutorials/arduino/arduino-wireless-communication-nrf24l01-tutorial/) to connect and use the nrfl24 to the Arduino Nano.

Since our project also use multiple ADCs, the guide in the link above is not complete.The schematic of ourcircuit on the glove is in the [bro-bot/electrical hardware/transceiver_glove.fzz](https://github.com/tdumais23/bro-bot/blob/master/electrical%20hardware/transceiver_glove.fzz) directory. All the connexions are shown in the file.

We used the color of the actual wires in the schematic on our project. We use stranded wires because the fingers are subject to motion. 

## Flash the Arduino Nano
For this step, you will need a mini USB cable and the Arduino Nano.

1. Connect your mini USB cable to the Arduino and to your computer with the Arduino IDE installed

2. Clone our project on your computer if it's not already done

3. Copy the **bro-bot/rf24/libraries/** folder inside your Arduino library folder (mine is in **C:\Users\user\Documents\Arduino\libraries**)

4. Open the **bro-bot/rf24/nano_transceiver/nano_transceiver.ino** in the Arduino IDE

5. Select the Arduino Nano board in **Tools-> Board->Arduino Nano**

6. Select the USB port at wich your Arduino is connected in **Tools-> Port**

7. Flash the Arduino by clicking on the download button (the arrow logo)



