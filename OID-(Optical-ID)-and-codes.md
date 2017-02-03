### OID
The Optical Identification (OID) is the Tip-Toi's method for coding numbers into patterns of black squares. These patterns are then printed on the surface of the Tip-Toi's products, read and decoded by the pen and used as input for the running script.

An OID is encoded in a pattern of 16 pixels that spans over a square of 1 mm x 1 mm. The pixels (0,05 mm x 0,05 mm each) of the first row and column span a 3 x 3 grid. The quaternary value of the remaining pixels is defined by the spacial deviation from the intersection in the grid:

![](http://i65.tinypic.com/jk7h53.jpg)

As the third pixel in the first column has a slight indent, the orientation of the pattern can be determined.

The raw value is obfuscated by using a mapping for some bytes:

![](http://www.mikrocontroller.net/attachment/235941/Tiptoi_Matrix_Bytecode_OID.png)


### OID 1.5 (used in TipToi)

Number of indices: 15,000  
Pattern size: 1.0 x 1.0 mm²  
Visual Interference: 2.8%  
Error Rate: < 0.5%  
(source: http://www.sonix.com.tw/category-en-956)

### OID Codes used by tttool

The tttool accepts non-raw OID codes to identify products and items.

The codes seem to be used in the following way (please correct if wrong):
* 0 onwards: Product Ids (WWW_Bauernhof 1, WWW_Weltatlas 45, ...)
* 999 downwards: Languages
* 1000..14999: Items.

For your own projects, it is suggested to use:
* 900 onwards: Product Ids.
* 1000..14999: Items.

