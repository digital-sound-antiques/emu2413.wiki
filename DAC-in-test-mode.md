From conclusion, there is no manufacturer intended hidden 4-bit DAC functionality. There is a way to realize DAC with normal channels by setting carefully test mode, frequency and voice registers. 

# A 4-bit DAC rumor
There was a rumor that YM2413 has 4-bit DAC test mode: The higher 4-bits of F-Number(L) register (R#16) behaves 
 4-bit DAC if some bits on test register (R#15) are on. 

The Clubguide Magazine #3, which was referred as the fact of 4-bit DAC mode, uses the following steps to stream 4-bit PCM data (Thanks [Laurens](https://twitter.com/Grauw/status/1208845242201509888) for detailed information).

- Write 255 to R#15 
- Write 255 to R#48
- Write 255 to R#32 
- Then send PCM `(data AND F0H)` to R#16

The following sample was recorded from real YM2413 chip by using the method above.

- [:sound: Audio Sample](https://soundcloud.com/user-822589629-417486145/ym2413-test-mode-4-bit-dac)

However, this does not mean that there is 4-bit DAC functionality. In this case, higher 4-bits of R#16 coincidentally behaves like 4-bit DAC.

# Why R#16 behaves as DAC?
The notatable point is that the TEST register (R#15) bit 2 is set in the case above. According to YM2413 TEST register section of [this document](https://siliconpr0n.org/archive/doku.php?id=vendor:yamaha:opl2), if bit 2 is set, the phase generator offset will resets to 0 every YM2413 slot cycle. The phase counter value will be fixed to the phase increment value which derived from f-number, block and and multiple level of instrument.

The phase counter is 19-bit length and the higher 10-bits are used as lookup index of sine ROM table. This means that, when the bit 2 of R#15 is set, we can lookup desired index of sine table by setting frequency registers (0x1n, 0x2n). Thus the desired DAC output can be obtained. 

Note that in the above case 255 is written to R#48. This select Electric Guitar(15) instrument and set minimum volume to the channel. Electric Guitar tone does not follow pure sine table. Thus the resulting output of writing R#16 might be a borken apporoximately DAC-like something.

We also need to pay attention that R#15 bit 0 is also set. This disables the envelope generator and its output will be forced to zero (max volume). It is no need to set bit 0, if we set sustainable tone by using user-defined envelope.