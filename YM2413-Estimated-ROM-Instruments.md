- These instruments have mainly been estimated by human eye and ear, with utilizing 192KHz/24bit audio recording from YM2413 real chip output. No oscilloscope is used.

# In HEX format
```
0x71,0x61,0x1e,0x17,0xd0,0x78,0x00,0x17, // 1: Violin
0x13,0x41,0x1a,0x0d,0xd8,0xf7,0x23,0x13, // 2: Guitar
0x13,0x01,0x99,0x00,0xf2,0xd4,0x21,0x23, // 3: Piano
0x11,0x61,0x0e,0x07,0x8d,0x64,0x70,0x27, // 4: Flute
0x32,0x21,0x1e,0x06,0xe1,0x76,0x01,0x28, // 5: Clarinet
0x31,0x22,0x16,0x05,0xe0,0x71,0x00,0x18, // 6: Oboe
0x21,0x61,0x1d,0x07,0x82,0x81,0x11,0x07, // 7: Trumpet
0x33,0x21,0x2d,0x13,0xb0,0x70,0x00,0x07, // 8: Organ
0x61,0x61,0x1b,0x06,0x64,0x65,0x10,0x17, // 9: Horn
0x41,0x61,0x0b,0x1b,0x85,0xf0,0x81,0x07, // A: Synthesizer
0x33,0x01,0x83,0x11,0xea,0xef,0x10,0x04, // B: Harpsichord
0x17,0xc1,0x20,0x07,0xfe,0xf7,0x22,0x22, // C: Vibraphone
0x61,0x50,0x0c,0x05,0xd2,0xf5,0x40,0x42, // D: Synthsizer Bass
0x01,0x01,0x56,0x03,0xe4,0x90,0x03,0x02, // E: Acoustic Bass
0x41,0x41,0x89,0x03,0xf1,0xe4,0xc0,0x13, // F: Electric Guitar
```

# MGSDRV MML
```
@16={ ; Violin		
;       TL FB		
        30, 7		
; AR DR SL RR KL MT AM VB EG KR WF		
  13, 0, 0, 0, 0, 1, 0, 1, 1, 1, 0,		
   7, 8, 1, 7, 0, 1, 0, 1, 1, 0, 1 }		
		
@17={ ; Guitar		
;       TL FB		
        26, 5		
; AR DR SL RR KL MT AM VB EG KR WF		
  13, 8, 2, 3, 0, 3, 0, 0, 0, 1, 1,		
  15, 7, 1, 3, 0, 1, 0, 1, 0, 0, 0 }		
		
@18={ ; Piano		
;       TL FB		
        25, 0		
; AR DR SL RR KL MT AM VB EG KR WF		
  15, 2, 2, 1, 2, 3, 0, 0, 0, 1, 0,		
  13, 4, 2, 3, 0, 1, 0, 0, 0, 0, 0 }		
		
@19={ ; Flute		
;       TL FB		
        14, 7		
; AR DR SL RR KL MT AM VB EG KR WF		
   8,13, 7, 0, 0, 1, 0, 0, 0, 1, 0,		
   6, 4, 2, 7, 0, 1, 0, 1, 1, 0, 0 }		
		
@20={ ; Clarinet		
;       TL FB		
        30, 6		
; AR DR SL RR KL MT AM VB EG KR WF		
  14, 1, 0, 1, 0, 2, 0, 0, 1, 1, 0,		
   7, 6, 2, 8, 0, 1, 0, 0, 1, 0, 0 }		
		
@21={ ; Oboe		
;       TL FB		
        22, 5		
; AR DR SL RR KL MT AM VB EG KR WF		
  14, 0, 0, 0, 0, 1, 0, 0, 1, 1, 0,		
   7, 1, 1, 8, 0, 2, 0, 0, 1, 0, 0 }		
		
@22={ ; Trumpet		
;       TL FB		
        29, 7		
; AR DR SL RR KL MT AM VB EG KR WF		
   8, 2, 1, 1, 0, 1, 0, 0, 1, 0, 0,		
   8, 1, 0, 7, 0, 1, 0, 1, 1, 0, 0 }		
		
@23={ ; Organ		
;       TL FB		
        45, 3		
; AR DR SL RR KL MT AM VB EG KR WF		
  11, 0, 0, 0, 0, 3, 0, 0, 1, 1, 0,		
   7, 0, 0, 7, 0, 1, 0, 0, 1, 0, 1 }		
		
@24={ ; Horn		
;       TL FB		
        27, 6		
; AR DR SL RR KL MT AM VB EG KR WF		
   6, 4, 1, 0, 0, 1, 0, 1, 1, 0, 0,		
   6, 5, 1, 7, 0, 1, 0, 1, 1, 0, 0 }		
		
@25={ ; Synthesizer		
;       TL FB		
        11, 3		
; AR DR SL RR KL MT AM VB EG KR WF		
   8, 5, 8, 1, 0, 1, 0, 1, 0, 0, 1,		
  15, 0, 0, 7, 0, 1, 0, 1, 1, 0, 1 }		
		
@26={ ; Harpsicode		
;       TL FB		
        3, 1		
; AR DR SL RR KL MT AM VB EG KR WF		
  14,10, 1, 0, 2, 3, 0, 0, 1, 1, 0,		
  14,15, 0, 4, 0, 1, 0, 0, 0, 0, 1 }		
		
@27={ ; Vibraphone		
;       TL FB		
        32, 7		
; AR DR SL RR KL MT AM VB EG KR WF		
  15,14, 2, 2, 0, 7, 0, 0, 0, 1, 0,		
  15, 7, 2, 2, 0, 1, 1, 1, 0, 0, 0 }		
		
@28={ ; Synthesizer Bass		
;       TL FB		
        12, 5		
; AR DR SL RR KL MT AM VB EG KR WF		
  13, 2, 4, 0, 0, 1, 0, 1, 1, 0, 0,		
  15, 5, 4, 2, 0, 0, 0, 1, 0, 1, 0 }		
		
@29={ ; Acoustic Bass		
;       TL FB		
        22, 3		
; AR DR SL RR KL MT AM VB EG KR WF		
  14, 4, 0, 3, 1, 1, 0, 0, 0, 0, 0,		
   9, 0, 0, 2, 0, 1, 0, 0, 0, 0, 0 }		
		
@30={ ; Electric Guitar		
;       TL FB		
        9, 3		
; AR DR SL RR KL MT AM VB EG KR WF		
  15, 1,12, 0, 2, 1, 0, 1, 0, 0, 0,		
  14, 4, 1, 3, 0, 1, 0, 1, 0, 0, 0 }		

9 v15 l2

9 o1 [@0cr4@16cr4>]8
9 o1 [@1cr4@17cr4>]8
9 o1 [@2cr4@18cr4>]8
9 o1 [@3cr4@19cr4>]8
9 o1 [@4cr4@20cr4>]8
9 o1 [@5cr4@21cr4>]8
9 o1 [@6cr4@22cr4>]8
9 o1 [@7cr4@23cr4>]8
9 o1 [@8cr4@24cr4>]8
9 o1 [@9cr4@25cr4>]8
9 o1 [@10cr4@26cr4>]8
9 o1 [@11cr4@27cr4>]8
9 o1 [@12cr4@28cr4>]8
9 o1 [@13cr4@29cr4>]8
9 o1 [@14cr4@30cr4>]8
```