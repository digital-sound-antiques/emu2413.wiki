# Is carrier attack rate 15?
It is possible to verify whether the carrier attack rate (AR) is 15 or not.
- First, select user-defined voice and set its carrier AR to 0.
- Key-on (at low enough freq to disable rate key-scale), then switch to the ROM instrument to be investegated without key-off.
- If the target's AR is 15, the envelope state will change decay phase immediately with the current attenuation level (-48db). Thus, the envelope sound will not be produced. Otherwise, attack phase will start and we can see the normal envelope output.

## Result 
|No.|Name|CAR AR=15?|
|-|-|-|
|1|Violin|NO|
|2|Guitar|YES|
|3|Piano|NO|
|4|Flute|NO|
|5|Clarinet|NO|
|6|Oboe|NO|
|7|Trumpet|NO|
|8|Organ|NO|
|9|Horn|NO|
|10|Synthesizer|YES|
|11|Harpsichord|NO|
|12|Vibraphone|YES|
|13|Synthesizer Bass|YES|
|14|Acoustic Bass|NO|
|15|Electric Guitar|NO|

# Is modulator AR 15?
It is possible to verify whether the modulator attack rate (AR) is 15 or not.
- First, select user-defined voice and set its modulator AR to 0.
- Key-on (at low enough freq to disable rate key-scale), then switch to the ROM instrument to be investegated without key-off.
- If the target's modulator AR is 15, the modulator envelope state will change decay phase immediately with the current attenuation level (-48db). Thus, there is no FM sound. i.e. pure sine (or half-sine, depends on WF=1 or not) wave will be produced. Otherwise, attack phase will start normally and FM sound will be produced.

## Result
|No.|Name|MOD AR=15?|
|-|-|-|
|1|Violin|NO|
|2|Guitar|YES|
|3|Piano|YES|
|4|Flute|NO|
|5|Clarinet|YES|
|6|Oboe|YES|
|7|Trumpet|NO|
|8|Organ|NO|
|9|Horn|NO|
|10|Synthesizer|NO|
|11|Harpsichord|YES|
|12|Vibraphone|YES|
|13|Synthesizer Bass|NO|
|14|Acoustic Bass|NO|
|15|Electric Guitar|YES|