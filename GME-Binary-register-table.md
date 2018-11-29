Purpose unknown.  
It comes right after the register init values.  
Only seen in GME-files with binary files.  
Consists of 32Bit values, usually "01 00 00 00".  

Example from "Der interaktive Globus":  

Only one "normal" register...  
  
    0x00041260:                                        01 00 01
    0x00041270: 00

...but 2014 of these 32 bit values:  

    0x00041270:    01 00 00 00 01 00 00 00 01 00 00 00 01 00 00
    (skipping 502 lines)
    0x000431E0: 00 01 00 00 00 01 00 00 00

In "Die verrueckte Weltreise" this seems to be a list of (_number of mediafiles_ - 1) 32bit values (0 or 1).