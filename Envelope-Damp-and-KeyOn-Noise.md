# About Envelope Damp
Unlike OPM/OPN families, YM2413's envelope has the Damping phase after every key-on before the attack. The following image is from the YM2413 application manual which describes the `DP` occured after key-on. In the DP phase, the envelope output is quickly damped to make the attack of next note smoothly without noise.

![](./images/damp/envelope.png)

The only thing the manual says is that the DP is 10ms. There is no more details about DP in it. 

# Observation
The author measured the length of DP. The rate equals to the RR=12 and is affected with key scale rate.
The following screenshot is an example wave of the actual damp phase, recorded from a real YM2413 chip.

![](./images/damp/damp.png)

Since the waveform is changing from the modulated wave to the sine wave during the DP, it is considered that DP exists on not only the carrier but also the modulator.

# Click Noise Problem
Although the DP is considered as a feature to reduce the key-on noise, a strange noise can often be found on the actual YM2413 playback around DP. The following screenshot shows the two notes sequentially key-on at fnum=172 and blk=6, recorded from a real YM2413 chip.

![](./images/damp/damp2.png)

where the following voice parameter is used.
```
; TL FB
   0, 4,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 0, 0, 0, 2, 1, 0, 1, 1, 0, 0, ; mod
  15, 4, 6, 7, 0, 5, 0, 1, 1, 0, 0  ; car
```



Ideally the two notes shape similar waveform. But in real, only the second note contains the click noise. The following is the zoomed waveform at the begining of the first note. There is no strange points.

![](./images/damp/damp2-1-zoom.png)

The next is a wavefome between the end of the first note and the begining of the second note. 

![](./images/damp/damp2-2-zoom.png)

A sine like wave block exists at the start of attack phase. This can be heard as a click noise.

The click noise cannot be eliminated even if we wait enough long time between the first and second notes.
To remove click noise, we need to enough attenuate the output level of modulator in advance before **key-off** of the first note.  

#  Expected Reason
The author think the carrier and the modulator envelopes are not synchronized with respect to the end of DP phase. In the previous example, the DP on the carrier ends earlier and the attack phase is started before the modulator DP finishes (Unlike envelope, it seems that the carrier phase is set to zero when the modulator DP is end).

The following picture depicts the case that the modulator envelope is sustainable and its SL is 0. The modulator DP remains after the carrier DP finishes.

![](./images/damp/model.png)

If a more higher SL value, for example, SL=8 is set, the begining of the second note is changed like following. The click noise is remarkably reduced.

![](./images/damp/damp-sl8.png)

By setting SL=10, the click noise is gone from the second note.

![](./images/damp/damp-sl10.png)

These observations are consistent with the model where the DP is not synchronized between the carrier and the modulator.

# Conclusion
Although the click noise is not so remarkable at lower frequency, considering the DP is a feature for reducing key-on noise, it is very strange that the DP behaves like such manner. The author personally thinks it is a bug-like behavior but it may be a intended specification to simplify the implementation.

Anyway there are a lot of musics which realize (may be not intentionally) clicky envelope based on this behavior. Emulators should emulate this DP feature carefully for accuracy.

Note that emu2413 <= 1.2.4 does not still emulate this behavior.
