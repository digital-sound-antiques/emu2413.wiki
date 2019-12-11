- AR=15 is verified on real chip by [this method](https://github.com/digital-sound-antiques/emu2413/wiki/Verifying-YM2413-ROM-instrument-AR).
- Release rate is still not verified for EG=1 instruments (will be verified soon).

# In HEX format
```
0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00, // 0: User
0x61,0x61,0x1e,0x17,0xf0,0x78,0x00,0x17, // 1: Violin
0x13,0x41,0x19,0x0e,0xf8,0xf8,0x23,0x13, // 2: Guitar
0x13,0x01,0x99,0x00,0xf2,0xd4,0x21,0x23, // 3: Piano
0x21,0x61,0x06,0x07,0xfd,0x64,0x90,0x27, // 4: Flute
0x32,0x21,0x1e,0x06,0xf1,0x76,0x01,0x28, // 5: Clarinet
0x21,0x22,0x16,0x05,0xf0,0x71,0x00,0x18, // 6: Oboe
0x21,0x61,0x1d,0x07,0x82,0x81,0x11,0x07, // 7: Trumpet
0x23,0x21,0x2d,0x16,0xb0,0x70,0x00,0x07, // 8: Organ
0x61,0x61,0x1b,0x06,0x64,0x65,0x10,0x17, // 9: Horn
0x41,0x61,0x0b,0x1b,0x85,0xf0,0x71,0x07, // A: Synthesizer
0x33,0x01,0x83,0x11,0xff,0xef,0x10,0x04, // B: Harpsichord
0x17,0xc1,0x20,0x07,0xfe,0xf7,0x22,0x22, // C: Vibraphone
0x61,0x50,0x0c,0x05,0xd2,0xf5,0x40,0x42, // D: Synthesizer Bass
0x01,0x01,0x56,0x03,0xf4,0xf0,0x03,0x02, // E: Acoustic Bass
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
|MOD| 0 | 0 | 0 | 1 | 3 | 0 |25 |6  |15 | 8 | 2 | 3 | 1 |
|CAR| 0 | 1 | 0 | 0 | 1 | 0 | - | - |15 | 8 | 1 | 3 | 0 |

# 3:PIANO
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 0 | 1 | 3 | 2 |25 |0  |15 | 2 | 2 | 1 | 0 |
|CAR| 0 | 0 | 0 | 0 | 1 | 0 | - | - |13 | 4 | 2 | 3 | 0 |

# 4:FLUTE
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 0 | 1 | 0 | 1 | 0 | 6 | 7 |15 |13 | 9 | 0 | 0 |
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
|MOD| 0 | 0 | 1 | 0 | 3 | 0 |11 |6  |11 | 0 | 0 | 0 | 0 |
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
|MOD| 0 | 0 | 1 | 1 | 3 | 2 | 3 | 1 |15 |15 | 1 | 0 | 0 |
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
|CAR| 0 | 0 | 0 | 1 | 1 | 0 | - | - |15 |0  | 0 | 2 | 0 |

# 15:ELECTRIC GUITAR
|OP |AM |PM |EG |KR |ML |KL |TL |FB |AR |DR |SL |RR |WF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|MOD| 0 | 1 | 0 | 0 | 1 | 2 | 9 | 3 |15 |1  |12 | 0 | 0 |
|CAR| 0 | 1 | 0 | 0 | 1 | 0 | - | - |14 |4  | 1 | 3 | 0 |
