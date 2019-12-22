This document describes a small trick to use YM2413's FM channel as D/A converter. The trick may not be limited to YM2413, however the author have not confirmed on other YM families.

# Basic idea
The cycle of phase generator can be stopped by writing 0 to f-number (fnum) register. So we can stop the phase increments when the channel reaches maximum ouptut level. In other words, we can sustain the level of the channel at the maximum level. 

After phase generator is stopped, the output level of that channel can be fully controlled through the 4-bit volume register. This means the channel can be used as 4-bit D/A.

# The method
The YM2413's volume register is 4-bit log-scale. So single channel is not enough for both volume and resolution. Here we use three FM channels (FM 6,7,8) to realize about 9-bit D/A functionality. It is similar to the way of well-known [PSG-PCM](http://www.msxdev.com/articles/psg_sample.php) approach.

## Setup
First, set instrument and frequency to the channels. It is important for choosing instrument that the modulator's attack is the fastest (i.e. AR=15) to make sure the modulator's envelope immediately reaches maximum level after key-on. The folloing sequence uses the Violin(1) ROM instrument. Any proper user-defiend tone can be also adopted.

|REGISTER|VALUE||
|-|-|-|
|0EH|0|disable rhythm mode|
|16H|08H|FM6 fnum(bit7:0)=8|
|17H|08H|FM7 fnum(bit7:0)=8|
|18H|08H|FM8 fnum(bit7:0)=8|
|46H|1FH|FM6 Violin, minimum volume|
|47H|1FH|FM7 Violin, minimum volume|
|48H|1FH|FM8 Violin, minimum volume|
|26H|10H|FM6 key-on, blk=0 fnum(bit8)=0|
|27H|10H|FM7 key-on, blk=0 fnum(bit8)=0|
|28H|10H|FM8 key-on, blk=0 fnum(bit8)=0|

## Wait for max output.
Then we need to wait some time until the channel reaches maximum output level.
If we assume pure-sine wave is produced from the channel, the time can be calulated by `T=(1000/freq/4)` milliseconds where `freq = fnum * 3579545 / 72 / (1<<19)`.

![](https://raw.githubusercontent.com/wiki/digital-sound-antiques/emu2413/images/1of4sine.png)

For example, T=330ms at fnum=8.

## Stream PCM data
Now the volume register is ready to use as D/A. The higher 4-bits of volume register is for [instrument number](https://github.com/digital-sound-antiques/emu2413/wiki/ROM-instrument-number-map).
The instrument should be set to pure-sine instrument whose envelope keeps the maxmum level after decay phase. Such instrument can be defined by user instrument register 00H to 07H values as follows.

```
01H,01H,3FH,00H,00H,F0H,0FH,0FH
```

However, if we want to play some music with PCM stream, it is better to avoid using user-defined instrument. 
To achive this, we need to find pure-sine like sound from [ROM instruments](https://github.com/digital-sound-antiques/emu2413/wiki/YM2413-Estimated-ROM-Instruments). Practically, the candidates are limited to either Flute(4) or Organ(8). Flute is almost similar to pure-sine but its output is 6dB smaller than maxmum level. Organ's output level is 0dB from the maximum but slightly different from pure-sine.

Here we choose Organ(8) as a pure-sine substitute and assume that `value` is a PCM value to write, the register sequence for D/A writing is as follows.

|REGISTER|VALUE||
|-|-|-|
|46H|8nH|FM6 Organ, volume n=DACTable[val][0]|
|47H|8nH|FM7 Organ, volume n=DACTable[val][1]|
|48H|8nH|FM8 Organ, volume n=DACTable[val][2]|

For optimized DACTable and generation code for YM2413, see [ym2413-dac-table.ts](https://github.com/digital-sound-antiques/node-spfm/blob/96fe32c2f0838f44d9c0b12c73ba80da51facb9e/src/filter/ym2413-dac-table.ts).
Since YM2413's volume register is the same as PSG (4-bit, log-scale, 3dB/step), [PCM on PSG](http://www.msxdev.com/articles/psg_sample.php) is useful to understand the table generation.

# Appendix: 4-bit D/A test mode?
There is a rumor that the higher 4-bits of register 10H behaves like 4-bit D/A when bit 0 and 3 of the test register (0FH) is on. However, the author have not confirmed that such functionality exists.
