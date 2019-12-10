# キャリアのARが15かどうか調べる / Is carrier attack rate 15?
キャリアのアタックレート(AR)が15かどうかは、次のようにして特定できる。
- キャリアのARを0に設定した自作音色を作って発音する。
- キーオフせず、そのまま調査対象のROM音色に切り替える。
- 切り替え先の音色のキャリアのARが15であれば、現時点の音量(0)のままディケイフェーズに進行するため、一切音が出ない。ARが15以外ならアタックフェーズの処理に入るため、音が出る。

It is possible to specify whether the carrier attack rate (AR) is 15 or not.
- First, select user-defined voice and set its carrier AR to 0.
- Key-on, then switch to the ROM instrument to be investegated without key-off.
- If the target's AR is 15, the envelope state changed decay phase immediately with the current attenuation level (-48db). Thus, the envelope sound will not be produced. Otherwise, attack phase will start and we can see the normal envelope output.

## 結果 / Results 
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

# モジュレータのARが15かどうか調べる / Is modulator AR 15?
モジュレータのアタックレートが15かどうかは、次のようにして調べられる。
- モジュレータのARを0に設定した自作音色を作って発音する。
- 調査したいROM音色へ切り替える。
- 切り替え先の音色のモジュレータのARが15なら、即座に音量0のままディケイフェーズに進行するため、モジュレータが発音しない。つまり、変調がかからず、キャリア側の波形（SIN波または半波整流されたSIN波）がそのまま出てくる。

It is possible to specify whether the modulator attack rate (AR) is 15 or not.
- First, select user-defined voice and set its modulator AR to 0.
- Key-on, then switch to the ROM instrument to be investegated without key-off.
- If the target's modulator AR is 15, the modulator envelope state changed decay phase immediately with the current attenuation level (-48db). Thus, there is no FM sound. i.e. pure sine (or half-sine, depends on WF=1 or not) wave will be produced. Otherwise, attack phase will start normally and FM sound will be produced.

## 調査結果 / Results
|No.|Name|MOD AR=15?|
|-|-|-|
|1|Violin|YES|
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