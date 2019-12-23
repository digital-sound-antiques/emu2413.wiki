The higher 4-bits of F-Number(L) register (0x10) behaves like 4-bit liear DAC if some bits on test register (0x0f) are on. According to this [document](https://siliconpr0n.org/archive/doku.php?id=vendor:yamaha:opl2#ym2413_vrc7), simply writing 0x09 to test register activates DAC mode. However, it did not work as far as the author tested.

Although the test register's bit specification is still unknown, the author simply confirmed that the following step works (Thanks [Laurens](https://twitter.com/Grauw/status/1208845242201509888) for detailed information).

- Write 0xff to reg 0x0f 
- Write 0xff to reg 0x3n  
- Write 0xff to reg 0x2n 
- Then send PCM (data & 0xf0) to reg 0x1n

where n=0,1,2,3. (n=8 also works, but it seems to be overwarp with other n's case).

In test mode, normal FM sysnthesis cannot be used. 