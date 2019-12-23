The higher 4-bits of F-Number(L) register (10H) behaves like 4-bit liear DAC if some bits on test register (0FH) is on. Even the test register's bit specification is still unknown, the author simply confirmed that the following step works (Thanks [Laurens](https://twitter.com/Grauw/status/1208845242201509888) for information).

- Write r# 0x30 to 0xff 
- Write r# 0x0f to 0xff
- Write r# 0x20 to 0xff
- Then send PCM (data & 0xf0) to 0x10

The above step is for FM1 channel but it seems also working on the other channels. However, when the author access multi-channels simultaneously, the DAC suddenly stops after a second.

In test mode, normal FM sysnthesis are disabled. 