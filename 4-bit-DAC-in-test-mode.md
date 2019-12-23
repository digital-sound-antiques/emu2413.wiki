The higher 4-bits of F-Number(L) register (10H) behaves like 4-bit DAC if some bits on test register (0FH) are on.

- [:sound: Audio Sample](https://soundcloud.com/user-822589629-417486145/ym2413-test-mode-4-bit-dac)

The author confirmed that the following step works (Thanks [Laurens](https://twitter.com/Grauw/status/1208845242201509888) for detailed information).

- Write `0FH` to R#0FH 
- Write `F0H` to R#3nH  
- Write `1FH` to R#2nH 
- Then send PCM `(data AND F0H)` to R#1nH

where n=0,1,2 or 3. (n=8 also works, but it seems to be overwarp with other n's case).

# Notes
- In this test mode, both phase counter and envelope units are stopped. Thus normal FM instrument sound cannot be produced. 
- DAC scale is not exactly linear since the output may be a value from sine-table, lookuped by halted phase counter. Further, this lookup does not follow pure sine curve since FM modulation is still alive.
- The author confirmed that PCM mask `(data AND F8H)` also works (5-bits DAC??).
