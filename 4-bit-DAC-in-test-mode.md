From conclusion, there is no manufacturer intended hidden 4-bit DAC functionality. There is a way to simulate DAC with YM2413 operator slots by setting carefully test mode, frequency and voice registers. 

# A 4-bit DAC rumor
There was a rumor that YM2413 has 4-bit DAC test mode: The higher 4-bits of F-Number(L) register (10H) behaves 
 4-bit DAC if some bits on test register (0FH) are on. 

The Clubguide Magazine #3, which was referred as the fact of 4-bit DAC mode, uses the following steps to stream 4-bit PCM data (Thanks [Laurens](https://twitter.com/Grauw/status/1208845242201509888) for detailed information).

- Write 255 to R#15 
- Write 255 to R#48
- Write 255 to R#32 
- Then send PCM `(data AND F0H)` to R#16

The following sample was recorded from real YM2413 chip by using the method above.

- [:sound: Audio Sample](https://soundcloud.com/user-822589629-417486145/ym2413-test-mode-4-bit-dac)

However, this does not mean that there is 4-bit DAC functionality. In this case, higher 4-bits of R#16 coincidentally behaves like 4-bit DAC.

# Realize DAC with Test Register.
The notatable point is that the TEST register (R#15) bit 2 is set in the case above. According to YM2413 TEST register section of [this document](https://siliconpr0n.org/archive/doku.php?id=vendor:yamaha:opl2), if bit 2 is set, the phase generator offset will resets to 0 every YM2413 slot cycle and the phase counter value will be fixed to the phase increment value which derived from f-number, block and and multiple level of instrument.

The phase counter is 19-bit length and the higher 10-bits are offset in sine ROM table. This means that we can index sine table by frequency registers (0x1n, 0x2n) and voice parameter. So when we set proper multiple level and proper value to frequency registers, the desired point of sine ROM table can be lookuped. This means that it is possible to use frequency registers as desired DAC.

In the Clubguide Magazine #3 case, R#15 bit 0 is also set. This disables the envelope generator and its output will be forced to zero (max volume). 