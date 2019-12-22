- These instruments have mainly been estimated by human eye and ear, with utilizing 192KHz/24bit audio recording from YM2413 real chip output. No oscilloscope is used.
- Clarinet, Trumpet and rhythm instruments are from [VRC7's presets](https://siliconpr0n.org/archive/doku.php?id=vendor:yamaha:opl2#opll_vrc7_patch_format).
- AR=15 or not is verified on real chip by [this method](https://github.com/digital-sound-antiques/emu2413/wiki/Verifying-YM2413-ROM-instrument-AR).

# In HEX format
```
0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00, // 0: Original
0x61,0x61,0x1e,0x17,0xf0,0x78,0x00,0x17, // 1: Violin
0x13,0x41,0x1a,0x0d,0xf8,0xf7,0x23,0x13, // 2: Guitar
0x13,0x01,0x99,0x00,0xf2,0xc4,0x21,0x23, // 3: Piano
0x11,0x61,0x0e,0x07,0xfd,0x64,0x70,0x27, // 4: Flute
0x32,0x21,0x1e,0x06,0xf1,0x76,0x01,0x28, // 5: Clarinet
0x21,0x22,0x16,0x05,0xf0,0x71,0x00,0x18, // 6: Oboe
0x21,0x61,0x1d,0x07,0x82,0x81,0x11,0x07, // 7: Trumpet
0x33,0x21,0x2d,0x13,0xb0,0x70,0x00,0x07, // 8: Organ
0x61,0x61,0x1b,0x06,0x64,0x65,0x10,0x17, // 9: Horn
0x41,0x61,0x0b,0x1b,0x85,0xf0,0x71,0x07, // A: Synthesizer
0x33,0x01,0x83,0x11,0xfa,0xef,0x10,0x04, // B: Harpsichord
0x17,0xc1,0x20,0x07,0xfe,0xf7,0x22,0x22, // C: Vibraphone
0x61,0x50,0x0c,0x05,0xd2,0xf5,0x40,0x42, // D: Synthesizer Bass
0x01,0x01,0x56,0x03,0xf4,0x90,0x03,0x02, // E: Acoustic Bass
0x41,0x41,0x89,0x03,0xf1,0xe4,0xc0,0x13, // F: Electric Guitar
0x01,0x01,0x18,0x0f,0xdf,0xf8,0x6a,0x6d, // R: Bass Drum
0x01,0x01,0x00,0x00,0xc8,0xd8,0xa7,0x68, // R: High-Hat(M) / Snare Drum(C)
0x05,0x01,0x00,0x00,0xf8,0xaa,0x59,0x55, // R: Tom-tom(M) / Top Cymbal(C)
```

# 1:VIOLIN
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 1 | 1 | 0 | 1 | 0 |30 |7  |15 | 0 | 0 | 0 | 0 |
|CAR| 0 | 1 | 1 | 0 | 1 | 0 | - | - |7  | 8 | 1 | 7 | 1 |

# 2:GUITAR
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 0 | 1 | 3 | 0 |26 | 5 |15 | 8 | 2 | 3 | 1 |
|CAR| 0 | 1 | 0 | 0 | 1 | 0 | - | - |15 | 7 | 1 | 3 | 0 |

# 3:PIANO
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 0 | 1 | 3 | 2 |25 |0  |15 | 2 | 2 | 1 | 0 |
|CAR| 0 | 0 | 0 | 0 | 1 | 0 | - | - |13 | 4 | 2 | 3 | 0 |

# 4:FLUTE
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 0 | 1 | 1 | 0 |14 | 7 |15 |13 | 7 | 0 | 0 |
|CAR| 0 | 1 | 1 | 0 | 1 | 0 | - | - | 6 | 4 | 2 | 7 | 0 |

# 5:CLARINET
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 1 | 1 | 2 | 0 |30 | 6 |15 | 1 | 0 | 1 | 0 |
|CAR| 0 | 0 | 1 | 0 | 1 | 0 | - | - | 7 | 6 | 2 | 8 | 0 |

# 6:OBOE
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 1 | 0 | 1 | 0 |22 | 5 |15 | 0 | 0 | 0 | 0 |
|CAR| 0 | 0 | 1 | 0 | 2 | 0 | - | - | 7 | 1 | 1 | 8 | 0 |

# 7:TRUMPET
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 1 | 0 | 1 | 0 |28 | 7 | 8 | 2 | 1 | 1 | 0 |
|CAR| 0 | 1 | 1 | 0 | 1 | 0 | - | - | 8 | 1 | 0 | 7 | 0 |

# 8:ORGAN
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 1 | 1 | 3 | 0 |45 |3  |11 | 0 | 0 | 0 | 0 |
|CAR| 0 | 0 | 1 | 0 | 1 | 0 | - | - | 7 | 0 | 0 | 7 | 1 |

# 9:HORN
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 1 | 1 | 0 | 1 | 0 |27 |6  | 6 | 4 | 1 | 0 | 0 |
|CAR| 0 | 1 | 1 | 0 | 1 | 0 | - | - | 6 | 5 | 1 | 7 | 0 |

# 10:SYNTHESIZER
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 1 | 0 | 0 | 1 | 0 |11 |2  |13 | 5 | 7 | 1 | 1 |
|CAR| 0 | 1 | 1 | 0 | 1 | 0 | - | - |15 | 0 | 0 | 7 | 1 |

# 11:HARPSICODE
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 1 | 1 | 3 | 2 | 3 | 1 |15 |10 | 1 | 0 | 0 |
|CAR| 0 | 0 | 0 | 0 | 1 | 0 | - | - |14 |15 | 0 | 4 | 1 |

# 12:VIBRAPHONE
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 0 | 1 | 7 | 0 |32 | 7 |15 |14 | 2 | 2 | 0 |
|CAR| 1 | 1 | 0 | 0 | 1 | 0 | - | - |15 |7  | 2 | 2 | 0 |

# 13:SYNTHESIZER BASS
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 1 | 1 | 0 | 1 | 0 |12 | 5 |13 |2  | 4 | 0 | 0 |
|CAR| 0 | 1 | 0 | 1 | 0 | 0 | - | - |15 |5  | 4 | 2 | 0 |

# 14:ACOUSTIC BASS
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 0 | 1 | 1 | 1 |22 | 3 |15 |4  | 0 | 3 | 0 |
|CAR| 0 | 0 | 0 | 1 | 1 | 0 | - | - | 9 |0  | 0 | 2 | 0 |

# 15:ELECTRIC GUITAR
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 1 | 0 | 0 | 1 | 2 | 9 | 3 |15 |1  |12 | 0 | 0 |
|CAR| 0 | 1 | 0 | 0 | 1 | 0 | - | - |14 |4  | 1 | 3 | 0 |

# MGSDRV MML for TEST
```
#opll_mode 1
#tempo 150
#title { "Estimated YM2413 ROM Instruments"}

@16 = { ; VIOLIN
;       TL FB
        30, 7,
; AR DR SL RR KL MT AM VB EG KR DT
  15, 0, 0, 0, 0, 1, 0, 1, 1, 0, 0,
   7, 8, 1, 7, 0, 1, 0, 1, 1, 0, 1 }

@17 = { ; GUITAR
;       TL FB
        26, 5,
; AR DR SL RR KL MT AM VB EG KR DT
  15, 8, 2, 3, 0, 3, 0, 0, 0, 1, 1,
  15, 7, 1, 3, 0, 1, 0, 1, 0, 0, 0 }

@18 = { ; PIANO
;       TL FB
        25, 0,
; AR DR SL RR KL MT AM VB EG KR DT
   15, 2, 2, 1, 2, 3, 0, 0, 0, 1, 0,
   13, 4, 2, 3, 0, 1, 0, 0, 0, 0, 0 }

@19 = { ; FLUTE
;       TL FB
        14, 7,
; AR DR SL RR KL MT AM VB EG KR DT
   15,13, 7, 0, 0, 1, 0, 0, 0, 1, 0,
    6, 4, 2, 7, 0, 1, 0, 1, 1, 0, 0 }

@20 = { ; CLARINET
;       TL FB
        30, 6,
; AR DR SL RR KL MT AM VB EG KR DT
   15, 1, 0, 1, 0, 2, 0, 0, 1, 1, 0,
    7, 6, 2, 8, 0, 1, 0, 0, 1, 0, 0 }

@21 = { ; OBOE
;       TL FB
        22, 5,
; AR DR SL RR KL MT AM VB EG KR DT
   15, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0,
    7, 1, 1, 8, 0, 2, 0, 0, 1, 0, 0 }

@22 = { ; TRUMPET
;       TL FB
        28, 7,
; AR DR SL RR KL MT AM VB EG KR DT
    8, 2, 1, 1, 0, 1, 0, 0, 1, 0, 0,
    8, 1, 0, 7, 0, 1, 0, 1, 1, 0, 0 }

@23 = { ; Organ
;       TL FB
        45, 3,
; AR DR SL RR KL MT AM VB EG KR DT
  11, 0, 0, 0, 0, 3, 0, 0, 1, 1, 0,
   7, 0, 0, 7, 0, 1, 0, 0, 1, 0, 1 }

@24 = { ; Horn
;       TL FB
        27, 6,
; AR DR SL RR KL MT AM VB EG KR DT
   6, 4, 1, 0, 0, 1, 0, 1, 1, 0, 0,
   6, 5, 1, 7, 0, 1, 0, 1, 1, 0, 0 }

@25 = { ; Synthe
;       TL FB
        11, 2,
; AR DR SL RR KL MT AM VB EG KR DT
  13, 5, 7, 1, 0, 1, 0, 1, 0, 0, 1,
  15, 0, 0, 7, 0, 1, 0, 1, 1, 0, 1 }

@26 = { ; Harpsicode
;       TL FB
         3, 1,
; AR DR SL RR KL MT AM VB EG KR DT
  15,10, 1, 0, 2, 3, 0, 0, 1, 1, 0,
  14,15, 0, 4, 0, 1, 0, 0, 0, 0, 1 }

@27 = { ; Vibraphone
;       TL FB
        32, 7,
; AR DR SL RR KL MT AM VB EG KR DT
  15,14, 2, 2, 0, 7, 0, 0, 0, 1, 0,
  15, 7, 2, 2, 0, 1, 1, 1, 0, 0, 0 }

@28 = { ; Synthesizer Bass
;       TL FB
        12, 5,
; AR DR SL RR KL MT AM VB EG KR DT
  13, 2, 4, 0, 0, 1, 0, 1, 1, 0, 0,
  15, 5, 4, 2, 0, 0, 0, 1, 0, 1, 0 }

@29 = { ; Acoustic Bass
;       TL FB
        22, 3,
; AR DR SL RR KL MT AM VB EG KR DT
  15, 4, 0, 3, 1, 1, 0, 0, 0, 0, 0,
   9, 0, 0, 2, 0, 1, 0, 0, 0, 0, 0 }

@30 = { ; Electric Guitar
;       TL FB
         9, 3,
; AR DR SL RR KL MT AM VB EG KR DT
  15, 1,12, 0, 2, 1, 0, 1, 0, 0, 0,
  14, 4, 1, 3, 0, 1, 0, 1, 0, 0, 0 }

9 v15
9 o1 [@0c1r4@16c1r4>]8
9 o1 [@1c1r4@17c1r4>]8
9 o1 [@2c1r4@18c1r4>]8
9 o1 [@3c1r4@19c1r4>]8
9 o1 [@4c1r4@20c1r4>]8
9 o1 [@5c1r4@21c1r4>]8
9 o1 [@6c1r4@22c1r4>]8
9 o1 [@7c1r4@23c1r4>]8
9 o1 [@8c1r4@24c1r4>]8
9 o1 [@9c1r4@25c1r4>]8
9 o1 [@10c1r4@26c1r4>]8
9 o1 [@11c1r4@27c1r4>]8
9 o1 [@12c1r4@28c1r4>]8
9 o1 [@13c1r4@29c1r4>]8
9 o1 [@14c1r4@30c1r4>]8
```