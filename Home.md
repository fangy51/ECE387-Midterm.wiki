### **Welcome to the ECE387-Midterm_YifanFang wiki!**
## Project: Lidar range sensor


**YouTube live demo link:**
Basic apply (display result on serial) > [https://youtu.be/EJtL1x808OA](https://youtu.be/EJtL1x808OA)
Together with LCD 1602 Module > [https://youtu.be/4Uymjrx-N8s](https://youtu.be/4Uymjrx-N8s)

**Report:**
This is my second work about micro-controller(the first one is LED_SOS). I use "TFmini lidar sensor" as the main hardware for this project. There is [TFmini library](https://learn.sparkfun.com/tutorials/tfmini---micro-lidar-module-hookup-guide/all) available online, however, I chose to write my code without library, so that I could have better/deep understanding about how lidar range sensor works. I firstly studied and wrote the basic apply code for Lidar sensor, which display data in serial monitor.(I learned how to call and use serial in arduino and UART, which receive and transmit data) Then I attempted to display results on 7-segments display, but I found this will require too many lines of hard code. So I changed to Liquid crystal display and studied code and circuit connection about it. As I do not have a potentiometer(contrast), I tried to use resistors with different ohms instead. Finally, I find out that resistors between 1k ohm and 10k ohm are suitable(Connect V0 of LCD-resistor-GND instead of Connect V0-contrast-Vcc & GND) and have the data display on LCD correctly.


**materials used:**
TFmini Lidar Sensor, LCD 1602 Module, Arduino UNO R3 board, wires, 5k ohm resistor and usb cable that link arduino with computer.



**interfaces("x" to UNO):**

TFMiNi: TXD to 12; RXD to 11; GND to GND; Vcc to 5V.

LCD 1602 module: VSS to GND; VDD to 5V; V0 to 5k ohm resistor to GND; RS to 8; RW to GND; E to 6; D4 to 5; D5 TO 4; D6 to 3; D7 to 2; A(LED+) to 5v; K(LED-) to GND.

**Use:**
measure distance (range: 30cm ~ 12m)

Hardware purchase link:
[TFMini](https://irlock.com/products/tfmini-rangefinder?variant=15818579050547&utm_campaign=gs-2018-09-19&utm_source=google&utm_medium=smart_campaign&gclid=EAIaIQobChMI8via2JPd4AIVGZ7ACh2NnwzQEAQYASABEgIgwfD_BwE) ,
[LCD 1602 Module](https://www.aliexpress.com/item/1602-16x2-Character-LCD-Display-Module-HD44780-Controller-Blue-Green-screen-blacklight-LCD1602-LCD-monitor-1602/32833333151.html?src=google&albslr=224144192&src=google&albch=shopping&acnt=494-037-6276&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&&albagn=888888&albcp=1582410664&albag=59754279756&trgt=296904914040&crea=en32833333151&netw=u&device=c&gclid=EAIaIQobChMIgN25_pPd4AIVjJ6zCh1ewwASEAkYBSABEgLMevD_BwE&gclsrc=aw.ds)