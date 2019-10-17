# Revision Overview

Here is a list of the hardware revision that have been seen so far. See below for the [component details](https://github.com/entropia/tip-toi-reveng/wiki/Hardware#component-details).

<sub>Feature/Revision</sub> | <sub>[A4](#revision-a4)         | <sub>[B3](#revision-b3)           | <sub>[B5](#revision-b5)           | <sub>[B6 (2 GB)](#revision-b6-2-gb)     | <sub>[B6 (4 GB)](#revision-b6-4-gb)   | <sub>[R5](#revision-r5)| <sub>[R1](#revision-r1)|
-----------------------|-------------------|-------------------|-------------------|-------------------|-----------------|-----------------|------------------|
<sub>**Media player**  | <sub>no           | <sub>no           | <sub>no           | <sub>no           | <sub>no         | <sub>yes       | <sub>no       |
<sub>**Microphone**    | <sub>no           | <sub>no           | <sub>no           | <sub>no           | <sub>no         | <sub>no        | <sub>yes      |
<sub>**Date**          | <sub>2010.3.26    | <sub>2010.06.21   | <sub>2010.11.29   | <sub>2012.2.14    | <sub>2012.2.14  | <sub>2014.8.26  | <sub>2018.2.7 |
<sub>**PCB Revision**  | <sub>1391A4       | <sub>1391B3       | <sub>1391B5       | <sub>1391B6       | <sub>1391B6     | <sub>1742R5     | <sub>2182R1 |
<sub>**PCB thickness** | <sub>0.7 mm       | <sub>?            | <sub>?            | <sub>0.8 mm       | <sub>0.8 mm     | <sub>?          | <sub>? |
<sub>**Controller**    | <sub>ZC3201       | <sub>ZC3202N      | <sub>ZC3202N      | <sub>ZC3202N      | <sub>ZC3202N    | <sub>ZC3203L    | <sub>ZC3203L |
<sub>**Quartz**        | <sub>24 MHz       | <sub>?            | <sub>?            | <sub>12 MHz       | <sub>12 Mhz     | <sub>?          | <sub>? |
<sub>**Flash size**    | <sub>512 MB       | <sub>512 MB       | <sub>512 MB       | <sub>2 GB         | <sub>4 GB       | <sub>4 GB       | <sub>4 GB |
<sub>**Usable flash size** | <sub>464 MB   | <sub>464 MB       | <sub>464 MB       | <sub>1.71 GB      | <sub>           | <sub>?          | <sub>3.878 GB |
<sub>**Flash type**    | <sub>HY27UF084G2B | <sub>HY27UF084G2B | <sub>HY27UF084G2B | <sub>H27UAG8T2BTR | <sub>MT29F32G08CBACA | <sub>H27UBG8T2CTR     | <sub>29F32G08CBADA |
<sub>**EEPROM**        | <sub>FM24C02B     | <sub>FM24C02B     | <sub>FM24C02B     | <sub>FM24C02B     | <sub>FM24C02B   | <sub>FM24C02B          | <sub>? |
<sub>**Encryption IC** | <sub>ZC90         | <sub>ZC90         | <sub>ZC90         | <sub>ZC90B        | <sub>ZC90B      | <sub>?          | <sub>? |
<sub>**Fuse RT1**      |<sub>no            | <sub>yes          | <sub>yes          |<sub>yes           | <sub>yes        | <sub>?          | <sub>? |
<sub>**Amplifier**     | <sub>8891UL       | <sub>8891UL       |                   | <sub>8891UL       | <sub>8891UL     | <sub>?          | <sub>? |
<sub>**Speaker**       | <sub>8 Ohm, 0.3 W | <sub>8 Ohm, 0.3 W |                   |                   |                 | <sub>?          | <sub>? |
<sub>**OID Decoder**   | <sub>SN9P601FG-301| <sub>?            | <sub>SN9P601FG-301|<sub>SN9P601FG-301 | <sub>SN9P601FG-301   | <sub>SN9P701(?) | <sub>? |
<sub>**S/N**           | <sub>AB......<br> G0......     | <sub>AB......          | <sub>AD......          | <sub>CA......?<br> CC......<br> CD......     | <sub>DC......?<br> DD......?| ? | <sub>? |
***

# Revision A4
This is the first version which was available on the market.

![front of PCB](https://cloud.githubusercontent.com/assets/6303021/11637874/590dbcd4-9d24-11e5-9c74-2b9de0e0331b.jpg)

![back of PCB](https://cloud.githubusercontent.com/assets/6303021/11637884/61e3328a-9d24-11e5-8a6c-05dcce3eb808.jpg)


***

# Revision B5

Most important changes from previous revision:
* improved controller ZC3202N instead of ZC3201  
  * 10 x 10 mm² body size -> 7 x 7 mm² body size  
  * 0.5 mm pin pitch -> 0.4 mm pin pitch

![front of PCB](https://cloud.githubusercontent.com/assets/6303021/21908023/6628fc00-d912-11e6-9143-6ad331328342.jpg)

![back of PCB](https://cloud.githubusercontent.com/assets/6303021/21908022/645f1f3a-d912-11e6-8781-e048087f9806.jpg)


***

# Revision B6 (2 GB)

Most important changes from previous revision:
* larger flash memory (2 GB instead of 512 MB)
* new version of encryption IC (ZC90B instead of ZC90)

![front of PCB](https://cloud.githubusercontent.com/assets/6303021/5909915/28065c3e-a5b5-11e4-84c3-bcb93c5d6bab.jpg)

![back of PCB](https://cloud.githubusercontent.com/assets/6303021/6091853/051aae6e-aec0-11e4-95d3-6fd14e4cb3ee.jpg)

***

# Revision B6 (4 GB)

Most important changes from previous revision:
* larger flash memory (4 GB instead of 2 GB)

![front side of PCB](https://cloud.githubusercontent.com/assets/6303021/6306394/88476610-b933-11e4-946e-32baa63ea3ab.jpg)  
![back side of PCB](https://cloud.githubusercontent.com/assets/6303021/6306397/94943b5a-b933-11e4-9d2a-180674618de8.jpg)  


***

# Revision R5

Most important changes from previous revision:
* media player
* ZC3203L instead of ZC3202N

![front side](https://cloud.githubusercontent.com/assets/6303021/21908420/f70e5002-d913-11e6-98eb-a0ccf99ac5a4.jpg)
![back side](https://cloud.githubusercontent.com/assets/6303021/21908425/f9f543ca-d913-11e6-8f78-c8503731f379.jpg)
![oid sensor](https://cloud.githubusercontent.com/assets/6303021/21908587/90cad210-d914-11e6-82cf-9ee0fdb7ebb2.jpg)


***


# Revision R1

Most important changes from previous revision:
* microphone added
* no media player anymore

![front side](https://user-images.githubusercontent.com/23215444/48795822-3cc21200-ecfe-11e8-8099-61b06213608f.jpg)
![back side](https://user-images.githubusercontent.com/23215444/48795827-3f246c00-ecfe-11e8-9c99-b790da7749a3.jpg)

***

# Component Details
(measured on Revision B6 (2GB) if not indicated differently)

## Main controller
Chomptech ZC3202N (in version A4: ZC3201)  
64-pin LQFP, most probably an SoC provided by Anyka based on AK11XX with ARM926EJ-S core    
<http://www.anyka.com/en/productInfo.aspx?id=77>
  
![Image of Chomptech ZC3202N](https://user-images.githubusercontent.com/6303021/67005746-9932da80-f0e3-11e9-9efd-ff5635b9aa95.jpg)

## Flash Memory
The WE signal is clocked with about 7.24 MHz from pin 60 of the main controller.

* Hynix HY27UF084G2B  
NAND 512 MB (512 Mbit x 8)  
Package: TSOP-48

* Hynix H27UAG8T2BTR  
NAND 2 MB (2 Gbit x 8)  
Package: TSOP-48
<http://www.farnell.com/datasheets/1641691.pdf>  

* Micron 29F32G08CBACA  
NAND 32 Gbit (32 Gbit x 8)  

![Image of Micron 29F32G08CBACA](https://user-images.githubusercontent.com/6303021/67005750-99cb7100-f0e3-11e9-932e-b074b31fd0cb.jpg)

## OID 1.5 image decoder
Sonix SN9P601FG-301  
LQFP48, crystal/RC, LVD & LDO built in, 2-wire interface V2 data output  
<http://www.sonix.com.cn/article-tw-1639-6656>  

[Specs of SN9P601FG (pdf)](http://www.sonix.com.tw/files/1/0A752D32E75CAF1AE05012ACA96428EE)

![Image of Sonix SN9P601FG-301](https://user-images.githubusercontent.com/6303021/67005751-99cb7100-f0e3-11e9-8f97-a7bc4d0f1e60.jpg)

7 test vias next to Sonix SN9P601FG-301:  
(via 1 = located next to the tip of the pen)  
Via 1: 3.4 V when powered on; very slowly discharging from about 300 mV after power-off  
Via 2: 3.4 V spikes of 7.6 ms in 1.0 s period; 900 ms high after power-on  
Via 3: I²C data to EEPROM (SDA)  
Via 4: I²C clock to EEPROM (SCL)   
Via 5: GND  
Via 6: 2.0 V when powered on  
Via 7: 3.4 V when powered on  

![I2C data transmission to EEPROM](https://cloud.githubusercontent.com/assets/6303021/5927382/6a7fdeec-a672-11e4-83b9-9b2712ca2bf4.png)  
yellow: via 4 (SCL), blue: via 3 (SDA)  

## EEPROM
Shanghai Fudan Microelectronics FM24C02B  
2 Kbit (256 x 8 bit)  
<http://www.fmsh.com/xqitadmin/uploadFiles/20120306113321.pdf>  
The first 48 bytes of the EEPROM content are read once about 2 s after power-on (probably for reading of OID configuration data).  
As the EEPROM is connected directly to the OID decoder and only control codes and OID codes are transmitted between OID decoder and MCU, the EEPROM seems not to be used for storing MCU relevant information.  

![Image of FM24C02B](https://user-images.githubusercontent.com/6303021/67005749-99cb7100-f0e3-11e9-98d6-2a24f3af0613.jpg)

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


## OID 1.5 sensor module
Sonix SNM9S102C2200A (not yet confirmed by IC marking)  
- sensor IC: 3.0 - 3.6V
- 12 mA (typ)., standby current: 50 µA (typ.)
- runs with up to 8 MHz
- 12-pin sensor module interface
- Programmable exposure/gain control through serial bus
- 2-bit nibble format for data output
- 8-bit ADC resolution
- built-in IR LEDs

<http://www.sonix.com.tw/article-cn-1664-7097>
[SNM9S102C2200A Spec v1.0 (pdf)](http://www.sonix.com.tw/files/1/5041E7ED1569E91DE050007F0100790E)

## Encryption IC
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
first: pin 4, second: pin 7

![Image of ZC90B](https://user-images.githubusercontent.com/6303021/67005748-99cb7100-f0e3-11e9-8afe-9e52ef4ee54e.jpg)

## Audio Amplifier
8891UL  
1.0 Watt

![Image of 8891UL](https://user-images.githubusercontent.com/6303021/67005747-9932da80-f0e3-11e9-8c7b-571761364cb3.jpg)

## Speaker
similar to Kingstate KDMG20008  
(see for example https://ch.farnell.com/kingstate/kdmg20008/lautsprecher-micro/dp/1502730?Ntt=1502730)

## Quartz
12.000 MHz

## Power button
36-ms flashes with a period of 10.34 s  
(measured at the via next to the green cable on the switch PCB)

## Fuse
This fuse protects the internal circuitry against overcurrent. It should have a resistance of 0 Ohm.
If it's blown for example because lines were shortcut during measurements, it has an extremely high resistance. In this case the pen is dead because it is not supplied by the battery voltage.

The fuse can be replaced for example by a Bourns SingleFuse SF-0603F100 (1 A) which is available from Voelkner.de.

![RT1](https://cloud.githubusercontent.com/assets/6303021/7401115/de24633a-eec1-11e4-8ced-8bce48484f00.jpg)







