The higher 4-bits of F-Number(L) register (0x10) behaves like 4-bit DAC if some bits on test register (0x0f) are on.

- [:sound: Audio Sample](https://soundcloud.com/user-822589629-417486145/ym2413-test-mode-4-bit-dac)

The author confirmed that the following step works (Thanks [Laurens](https://twitter.com/Grauw/status/1208845242201509888) for detailed information).

- Write 0x0f to reg 0x0f 
- Write 0xf0 to reg 0x3n  
- Write 0x1f to reg 0x2n 
- Then send PCM (data & 0xf0) to reg 0x1n

where n=0,1,2 or 3. (n=8 also works, but it seems to be overwarp with other n's case).

# Notes
- In this test mode, both phase counter and envelope units are stopped. Thus normal FM instrument sound cannot be produced. 
- DAC scale is not linear. The output may be a value from sine-table, lookuped by halted phase counter. This lookup does not follow pure sine curve since FM modulation is still alive.
