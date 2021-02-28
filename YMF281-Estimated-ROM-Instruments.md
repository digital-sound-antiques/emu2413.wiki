- The most parameters are based on [Chabin](https://twitter.com/ymf281)'s ROM pathes and [plgDavid's YMF281B ROM patches](https://github.com/plgDavid/misc/wiki/Copyright-free-OPLL(x)-ROM-patches).
- All instruments have been roughly verified on the real YMF281 chip by human eye and ear, with utilizing 192KHz/24bit audio recording from a YM2413B real chip. No oscilloscope is used.

# In HEX format

```
0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00, // @0: User
0x62,0x21,0x1a,0x07,0xf0,0x6f,0x00,0x16, // @1: Electric Strings (form Chabin's patch)
0x40,0x10,0x45,0x00,0xf6,0x83,0x73,0x63, // @2: Bow Wow (based on plgDavid's patch, KSL fixed)
0x13,0x01,0x99,0x00,0xf2,0xc3,0x21,0x23, // @3: Electric Guitar (similar to YM2413 @3 but different DR(C))
0x01,0x61,0x0b,0x0f,0xf9,0x64,0x70,0x17, // @4: Organ (based on Chabin, TL/DR fixed)
0x32,0x21,0x1e,0x06,0xe1,0x76,0x01,0x28, // @5: Clarinet (idential to YM2413 @5)
0x60,0x01,0x82,0x0e,0xf9,0x61,0x20,0x27, // @6: Saxophone (based on plgDavid, PM/EG fixed)
0x21,0x61,0x1c,0x07,0x84,0x81,0x11,0x07, // @7: Trumpet (similar to YM2413 @7 but different TL/DR(M))
0x37,0x32,0xc9,0x01,0x66,0x64,0x40,0x28, // @8: Street Organ (from Chabin)
0x01,0x21,0x07,0x03,0xa5,0x71,0x51,0x07, // @9: Synth Brass (based on Chabin, TL fixed)
0x06,0x01,0x5e,0x07,0xf3,0xf3,0xf6,0x13, // @A: Electric Piano (based on Chabin, DR/RR/KR fixed)
0x00,0x00,0x18,0x06,0xf5,0xf3,0x20,0x23, // @B: Bass (based on Chabin, EG fixed) 
0x17,0xc1,0x24,0x07,0xf8,0xf8,0x22,0x12, // @C: Vibraphone (identical to YM2413 @C)
0x35,0x64,0x00,0x00,0xff,0xf3,0x77,0xf5, // @D: Chimes (from plgDavid)
0x11,0x31,0x00,0x07,0xdd,0xf3,0xff,0xfb, // @E: Tom Tom II (from plgDavid)
0x3a,0x21,0x00,0x07,0x80,0x84,0x0f,0xf5, // @F: Noise (based on plgDavid, AR fixed)
```

# MGSDRV MML

```
#opll_mode 0
#tempo 120

@15={ ; Reset
;       TL FB
        63, 0,
; AR DR SL RR KL MT AM VB EG KR WF
  15,15,15,15, 0, 1, 0, 0, 0, 1, 0,
   0,15,15,15, 0, 1, 0, 0, 0, 1, 0 }

@16={ ; @1 Electric Strings (from Chabin)
;       TL FB
        26, 7,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 0, 0, 0, 0, 2, 0, 1, 1, 0, 0,
   6,15, 1, 6, 0, 1, 0, 0, 1, 0, 0 }

@17={ ; @2 Bow wow (from PortaFM)
;       TL FB
         5, 0,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 6, 7, 3, 1, 0, 0, 0, 0, 0, 0,
   8, 3, 6, 3, 0, 0, 0, 0, 0, 1, 0 }

@18={ ; @3 Electric Guitar (slightly different from YM2413 @3 Piano)
;       TL FB
        25, 0,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 2, 2, 1, 2, 3, 0, 0, 0, 1, 0,
  12, 3, 2, 3, 0, 1, 0, 0, 0, 0, 0 }

@19={ ; @4 Organ (from PortaFM)
;       TL FB
        11, 7,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 9, 7, 0, 0, 1, 0, 0, 0, 0, 1,
   6, 4, 1, 7, 0, 1, 0, 1, 1, 0, 0 }

@20={ ; @5 Clarinet (idential to YM2413 @5 Clarinet)
;       TL FB
        30, 6,
; AR DR SL RR KL MT AM VB EG KR WF
  14, 1, 0, 1, 0, 2, 0, 0, 1, 1, 0,
   7, 6, 2, 8, 0, 1, 0, 0, 1, 0, 0 }

@21={ ; @6 Saxophone (from PortaFM)
;       TL FB
         2, 6,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 9, 2, 0, 2, 0, 0, 1, 1, 0, 1,
   6, 1, 2, 7, 0, 1, 0, 0, 0, 0, 0 }

@22={ ; @7 Trumpet (slightly different from YM2413 @7 Trumpet)
;       TL FB
        27, 7,
; AR DR SL RR KL MT AM VB EG KR WF
   8, 4, 1, 1, 0, 1, 0, 0, 1, 0, 0,
   8, 1, 0, 7, 0, 1, 0, 1, 1, 0, 0 }

@23={ ; @8 Street Organ (from Chabin)
;       TL FB
         9, 1,
; AR DR SL RR KL MT AM VB EG KR WF
   6, 6, 4, 0, 3, 7, 0, 0, 1, 1, 0,
   6, 4, 2, 8, 0, 2, 0, 0, 1, 1, 0 }

@24={ ; @9 Synth Brass (based on Chabin, TL fixed)
;       TL FB
         7, 3,
; AR DR SL RR KL MT AM VB EG KR WF
  10, 5, 5, 1, 0, 1, 0, 1, 0, 0, 0,
   7, 1, 0, 7, 0, 1, 0, 1, 1, 0, 0 }

@25={ ; @10 Electric Piano  (based on Chabin, DR/RR fixed)
;       TL FB
        30, 7,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 3,15, 6, 1, 6, 0, 0, 0, 0, 0,
  15, 3, 1, 3, 0, 1, 0, 0, 0, 0, 0 }

@26={ ; @11 Bass (based on Chabin, EG fixed)
;       TL FB
        24, 6,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 5, 2, 0, 0, 0, 0, 0, 0, 0, 0,
  15, 3, 2, 3, 0, 0, 0, 0, 0, 0, 0 }

@27={ ; @12 Vibraphone (identical to YM2413 @12 Vibraphone)
;       TL FB
        36, 7,
; AR DR SL RR KL MT AM VB EG KR WF
  15, 8, 2, 2, 0, 7, 0, 0, 0, 1, 0,
  15, 8, 1, 2, 0, 1, 1, 1, 0, 0, 0 }

@28={ ; @13 Chimes (from PortaFM)
;       TL FB
         0, 0,
; AR DR SL RR KL MT AM VB EG KR WF
  15,15, 7, 7, 0, 5, 0, 0, 1, 1, 0,
  15, 3,15, 5, 0, 4, 0, 1, 1, 0, 0 }

@29={ ; @14 Tom Tom II (from PortaFM)
;       TL FB
         0, 7,
; AR DR SL RR KL MT AM VB EG KR WF
  13,13,15,15, 0, 1, 0, 0, 0, 1, 0,
  15, 3,15,11, 0, 1, 0, 0, 1, 1, 0 }

@30={ ; @15 Noise (based on PortaFM, AR fixed)
;       TL FB
         0, 7,
; AR DR SL RR KL MT AM VB EG KR WF
   8, 0, 0,15, 0,10, 0, 0, 1, 0, 0,
   8, 4,15, 5, 0, 1, 0, 0, 1, 0, 0 }

*0 = { c&c&c&c }
*1 = { r8@15c16r16 } ; to damp envelope

9 v15 l8

9 o1 [@0*0*1 @16*0*1 >]8 r
9 o1 [@1*0*1 @17*0*1 >]8 r 
9 o1 [@2*0*1 @18*0*1 >]8 r
9 o1 [@3*0*1 @19*0*1 >]8 r
9 o1 [@4*0*1 @20*0*1 >]8 r
9 o1 [@5*0*1 @21*0*1 >]8 r
9 o1 [@6*0*1 @22*0*1 >]8 r
9 o1 [@7*0*1 @23*0*1 >]8 r
9 o1 [@8*0*1 @24*0*1 >]8 r
9 o1 [@9*0*1 @25*0*1 >]8 r
9 o1 [@10*0*1 @26*0*1 >]8 r
9 o1 [@11*0*1 @27*0*1 >]8 r
9 o1 [@12*0*1 @28*0*1 >]8 r
9 o1 [@13*0*1 @29*0*1 >]8 r
9 o1 [@14*0*1 @30*0*1 >]8 r
```