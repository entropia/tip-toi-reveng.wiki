Offset to the game table lies at '0x0010'

Example from WWW Bauernhof

    0001703d  0c 00 00 00 71 70 01 00  35 7a 01 00 91 7f 01 00
              aa aa aa aa bb bb bb bb  bb bb bb bb bb bb bb bb
    0001704d  cd 82 01 00 59 8a 01 00  e7 8e 01 00 4f 97 01 00 
              bb bb bb bb bb bb bb bb  bb bb bb bb bb bb bb bb
    0001705d  0f 9f 01 00 c7 9f 01 00  69 a1 01 00 69 ad 01 00 
              bb bb bb bb bb bb bb bb  bb bb bb bb bb bb bb bb
    0001706d  fb b2 01 00 
              bb bb bb bb

**a:** 32bit counter (number of [[games|GME Games]])  
**b:** a * 32bit pointer to [game header](https://github.com/entropia/tip-toi-reveng/wiki/GME-Games)