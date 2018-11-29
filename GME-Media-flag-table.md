  * it comes right after the register init values.  
  * only seen in GME-files with binary files.  
  * consists of 32bit values, usually "01 00 00 00".  
  * the number of 32bit values corresponds to the number of media files.
  * for "Die verrueckte Weltreise" all values are "01 00 00 00" (== 1) except for media files 205 and 234 where it is "00 00 00 00" (== 0). 
  * Purpose unknown.

### Old speculation, probably wrong:

Example from "Der interaktive Globus":  

Only one "normal" register...  
  
    0x00041260:                                        01 00 01
    0x00041270: 00

...but 2014 of these 32 bit values:  

    0x00041270:    01 00 00 00 01 00 00 00 01 00 00 00 01 00 00
    (skipping 502 lines)
    0x000431E0: 00 01 00 00 00 01 00 00 00
