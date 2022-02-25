(measured on Revision B6 (2GB) if not indicated differently)

![PCB overview](https://cloud.githubusercontent.com/assets/6303021/6306394/88476610-b933-11e4-946e-32baa63ea3ab.jpg)

## Main controller
Chomptech ZC3202N (in version A4: ZC3201); ChipID: "1090"  
64-pin LQFP, an SoC provided by Anyka based on AK1050 with ARM926EJ-S core  
<http://www.anyka.com/en/productInfo.aspx?id=77>

<IMG SRC="https://user-images.githubusercontent.com/6303021/67005746-9932da80-f0e3-11e9-9efd-ff5635b9aa95.jpg" height=200 alt="Image of Chomptech ZC3202N">
<br><br>  

### Standard mode
* Boots from external flash memory and executes code from there (paging by MMU?)
* Power supply is controlled by the on-board circuitry (auto-hold)
* The ID of the NAND flash is output at the start of the boot process with 115200 bps on GPIO13 (pin 39):
<IMG SRC="https://user-images.githubusercontent.com/6303021/97111680-8da7c580-16e0-11eb-9ee5-bc532f41ef53.png">

### Mass Storage Boot
<i><b>(IMPORTANT: All information shown in this section was compiled from information freely available on the Internet and confirmed by own experiments. It is provided without any guarantee and may be erroneous!)</b></i>

GPIO13 (pin 39) pulled to low (eg. by a 1 kOhm resistor) during power-up:
* The string "Snowbird2_Massboot>" and some other bytes are sent via GPIO13 in UART protocol with 38400 bps immediately after start-up
* Ready for firmware update via USB
* The TT is powered down as soon as the power button is released!

### UART Boot
<i><b>(IMPORTANT: All information shown in this section was compiled from information freely available on the Internet and confirmed by own experiments. It is provided without any guarantee and may be erroneous!)</b></i>

GPIO9 (pin 37, accessible on Revision B6 between R66 and R67) pulled to low (eg. by a 1 kOhm resistor) during power-up:
* The string "SNOWBIRD2-BIOS>#" is sent via GPIO13 (pin 39) in UART protocol with 38400 bps immediately after start-up
* Commands can be sent to the SOC via GPIO12 (pin 36): "download", "setvalue", "go", "dump"  
Remark: Cut the connection between GPIO12 and the power button module for this purpose!
* Commands need to be terminated with a carriage return character('\r')
* Input should be sent character by character and not all at once, otherwise this may lead to "communication errors"
* The data transmitted over UART is usually echoed back
* Addresses need to be given as hexadecimal numbers without "0x" prefix
* BIOS: 0x00000000 - 0x0000FFFF, Registers: 0x04000000 - 0x040AFFFF, RAM: 0x08000000 - 0802FFFF
* Check out _Realterm_ for communicating with the SOC (also for downloading of dumps and uploading of ARM code into RAM)
* The TT is powered down as soon as the power button is released!
* The tool [snowbirdopter](https://github.com/maehw/snowbirdopter) has been written for the Tiptoi to perform the low level commands ("download", "go", etc.) automatically. It can be used to run own executables and find out more about the execution environment.

Contact locations in Rev. B6 | Circle
--- | ---
<IMG SRC="https://user-images.githubusercontent.com/6303021/77105010-3b514880-6a1d-11ea-991f-743c07136f38.jpg" height=200 alt="GND, GPIO13, RESET"> | green: RESET (pin 29)<br>red: GPIO13/TXD (pin 39)<br>blue: GND
<IMG SRC="https://user-images.githubusercontent.com/6303021/77105055-4f954580-6a1d-11ea-9cb9-768a70ab5c7f.jpg" height=200 alt="GPIO9"> | red: GPIO9 (pin 37)
<IMG SRC="https://user-images.githubusercontent.com/6303021/77105098-5f148e80-6a1d-11ea-8b4f-e2f5b20febd7.jpg" height=200 alt="GPIO12"> | red: GPIO12/RXD (pin 36)

***

## NAND Flash Memory
The WE signal is clocked with about 7.24 MHz from pin 60 of the main controller.
The name of the NAND chip is output during normal operation and USB drive mode on GPIO13 repeatedly with 115.200 bps 8N1 (e.g. "Hynix H27UAG8T2B").

* Hynix HY27UF084G2B  
NAND 512 MB (512 Mbit x 8)  
Package: TSOP-48

* Hynix H27UAG8T2BTR  
NAND 2 MB (2 Gbit x 8)  
Package: TSOP-48
<http://www.farnell.com/datasheets/1641691.pdf>  

* Micron 29F32G08CBACA  
NAND 32 Gbit (32 Gbit x 8)  

<IMG SRC="https://user-images.githubusercontent.com/6303021/67005750-99cb7100-f0e3-11e9-932e-b074b31fd0cb.jpg" height=200 alt="Image of Micron 29F32G08CBACA">

***

## OID 1.5 sensor module
Sonix SNM9S102C2200A (not yet confirmed by IC marking)  
- CMOS digital image sensor IC Sonix SN9S102CE: 3.0 - 3.6V
- 12 mA (typ)., standby current: 50 µA (typ.)
- runs with up to 8 MHz
- 12-pin sensor module interface
- Programmable exposure/gain control through serial bus
- 2-bit nibble format for data output
- 8-bit ADC resolution
- built-in IR LEDs

<http://www.sonix.com.tw/article-cn-1664-7097>
[SNM9S102C2200A Spec v1.0 (pdf)](http://www.sonix.com.tw/files/1/5041E7ED1569E91DE050007F0100790E)

<IMG SRC="https://user-images.githubusercontent.com/6303021/67024311-7cf36580-f104-11e9-988e-220c7523e392.jpg" height=200 alt="Image of head 1">
<IMG SRC="https://user-images.githubusercontent.com/6303021/67024312-7cf36580-f104-11e9-9ba7-77146eef250e.jpg" height=200 alt="Image of head 2">
<IMG SRC="https://user-images.githubusercontent.com/6303021/67024314-7cf36580-f104-11e9-9ee5-92b279b95f7d.jpg" height=200 alt="Image of sensor module 1">
<IMG SRC="https://user-images.githubusercontent.com/6303021/67024315-7cf36580-f104-11e9-9178-a3c09b765800.jpg" height=200 alt="Image of sensor module 2">  

Image sensor die (click for full resolution):  
[<IMG SRC="https://user-images.githubusercontent.com/6303021/155767161-7c04dc0f-b962-49de-bdce-fbbb48fd39a4.jpg" height=200>](https://user-images.githubusercontent.com/6303021/155767161-7c04dc0f-b962-49de-bdce-fbbb48fd39a4.jpg)  
<sup><i>(image by @Siliconinsider)</i></sup>

Same as found in Revision R5:  
<IMG SRC="https://cloud.githubusercontent.com/assets/6303021/21908587/90cad210-d914-11e6-82cf-9ee0fdb7ebb2.jpg" height=200 alt="Image of sensor">
***

## OID 1.5 image decoder
Sonix SN9P601FG-301  
LQFP48, crystal/RC, LVD & LDO built in, 2-wire interface V2 data output  
<http://www.sonix.com.cn/article-tw-1639-6656>  

[Specs of SN9P601FG (pdf)](http://www.sonix.com.tw/files/1/0A752D32E75CAF1AE05012ACA96428EE)

<IMG SRC="https://user-images.githubusercontent.com/6303021/67005751-99cb7100-f0e3-11e9-8f97-a7bc4d0f1e60.jpg" height=200 alt="Image of Sonix SN9P601FG-301">

7 test vias next to Sonix SN9P601FG-301:  
(via 1 = located next to the tip of the pen)  
Via 1: 3.4 V when powered on; very slowly discharging from about 300 mV after power-off  
Via 2: 3.4 V spikes of 7.6 ms in 1.0 s period; 900 ms high after power-on  
Via 3: I²C data to EEPROM (SDA)  
Via 4: I²C clock to EEPROM (SCL)   
Via 5: GND  
Via 6: 2.0 V when powered on  
Via 7: 3.4 V when powered on  

***

## EEPROM
Shanghai Fudan Microelectronics FM24C02B  
2 Kbit (256 x 8 bit)  
<http://www.fmsh.com/xqitadmin/uploadFiles/20120306113321.pdf>  
The first 48 bytes of the EEPROM content are read once about 2 s after power-on (probably for reading of OID configuration data).  
As the EEPROM is connected directly to the OID decoder and only control codes and OID codes are transmitted between OID decoder and SOC, the EEPROM seems not to be used for storing SOC relevant information.  

<IMG SRC="https://user-images.githubusercontent.com/6303021/67005749-99cb7100-f0e3-11e9-98d6-2a24f3af0613.jpg" height=200 alt="Image of FM24C02B">

Content of EEPROM from Rev B6(4GB):  
`00: 06 07 01 50 06 08 01 2c 04 73 01 2c 04 b8 00 00    ???P???,?s?,??..`  
`10: 04 b9 01 f4 04 ba 46 50 04 bb 48 44 04 bc 01 f3    ??????FP??HD????`  
`20: 04 bd 03 e7 04 be 48 43 04 bf 4a 37 aa cc ac ac    ??????HC??J7????`  
`30: aa cc ac ac aa cc ac ac aa cc ac ac 01 80 01 00    ???????????????.`  
`40: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`50: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`60: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`70: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`80: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`90: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`a0: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`b0: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`c0: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`d0: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`e0: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  
`f0: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff    ................`  

***

## Crypto IC
Chomptech ZC90B (in version sold in 2010: ZC90)  
unknown spec  
Pin 1: VDD (3.3 V)  
Pin 2: constant low  
Pin 3: constant low  
Pin 4: data transmission after power-on and when LED is flashing  
Pin 5: analog spike after power-on  
Pin 6: constant low  
Pin 7: data transmission after power-on and when LED is flashing  
Pin 8: constant low, probably GND  

![ZC90B - Pin 4](https://cloud.githubusercontent.com/assets/6303021/5910076/cbf5a0a6-a5b6-11e4-9ee6-3108a1c4f2c1.png)
![ZC90B - Pin 7](https://cloud.githubusercontent.com/assets/6303021/5910108/204bb050-a5b7-11e4-86dd-d9112a0e1b91.png)  
left: pin 4, right: pin 7

<IMG SRC="https://user-images.githubusercontent.com/6303021/67005748-99cb7100-f0e3-11e9-8afe-9e52ef4ee54e.jpg" height=200 alt="Image of ZC90B">

***

## Audio Amplifier
8891UL  
1.0 Watt

<IMG SRC="https://user-images.githubusercontent.com/6303021/67005747-9932da80-f0e3-11e9-8c7b-571761364cb3.jpg" height=200 alt="Image of 8891UL">

***

## Speaker

Specification: 8 Ohms, 0.3 Watts

similar to Kingstate KDMG20008  
(see for example https://ch.farnell.com/kingstate/kdmg20008/lautsprecher-micro/dp/1502730?Ntt=1502730)

***

## Quartz
12.000 MHz

***

## Power button
36-ms flashes with a period of 10.34 s  
(measured at the via next to the green cable on the switch PCB)

Testpoints T2 and T3 can be used to add an extra On/Off Switch (Version 2 Pen)

At least in Rev. A4 the power button includes a LED. It is soldered on a separate tiny PCB labeled "1399A0".
The power button PCB is connected to the main PCB using four cables:

* The red cable connects #1 from the main PCB to #1 of the power button PCB. 
* The black cable connects #2 from the main PCB to #2 of the power button PCB. 
* The green cable connects #3 from the main PCB to #3 of the power button PCB. 
* The blue cable connects #4 from the main PCB to #4 of the power button PCB.

The LED is connected between pins #3 and #4, the normally open (n.o.) switch is connected between pins #1 and #2.


With wiring:

<IMG SRC="https://user-images.githubusercontent.com/6305922/100770109-3262a480-33fd-11eb-932b-b887b7b505aa.jpg" height=200 alt="Power button (front)"> <IMG SRC="https://user-images.githubusercontent.com/6305922/100770107-31317780-33fd-11eb-80d4-587abd1a287e.jpg" height=200 alt="Power button (back)"> 

Without wiring, more detailed:

<IMG SRC="https://user-images.githubusercontent.com/6303021/100771036-380cba00-33fe-11eb-9940-1e5c2f29999e.jpg" height=200 alt="Power button PCB (front)"> <IMG SRC="https://user-images.githubusercontent.com/6303021/100771106-4bb82080-33fe-11eb-9ac5-f97fcf55922b.jpg" height=200 alt="Power button PCB (back)">



***

## Fuse
This fuse protects the internal circuitry against overcurrent. It should have a resistance of 0 Ohm.
If it's blown for example because lines were shortcut during measurements, it has an extremely high resistance. In this case the pen is dead because it is not supplied by the battery voltage.

The fuse can be replaced for example by a Bourns SingleFuse SF-0603F100 (1 A) which is available from Voelkner.de.

![RT1](https://cloud.githubusercontent.com/assets/6303021/7401115/de24633a-eec1-11e4-8ced-8bce48484f00.jpg)



