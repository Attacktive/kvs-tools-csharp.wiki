# KTSR Header
Based on [the document](http://wiki.xentax.com/index.php/Koei_Tecmo_Audio_SRSA_SRST)

## Header Chunk (64 bytes)
```
4 bytes (char)   // chunk magic: "KTSR" (fixed)
4 bytes (uint32) // chunk type: "0x02 0x94 0xDD 0xFC" (fixed)
1 bytes (uint16) // version(?): "1" (have seen nothing else so far)
2 byte           // nulls (fixed)
1 byte (uint8)   // platform: 0x01 - PC, 0x03 - PS Vita, 0x04 - Switch
4 bytes          // game ID
8 bytes          // nulls (fixed)
4 bytes (uint32) // file size
4 bytes (uint32) // file size (repeated)
32 bytes         // nulls (fixed)
```

## Entries (per "source"; 36 byte header)
```
4 bytes (uint32)  // config(?): "0x09 0xD4 0xF4 0x15" (fixed) … ①
4 bytes (uint32)  // total size of the entry including ①: "0x61 0x72 0xDB 0xA8" … ②
4 bytes (uint32)  // unknown: "0xC9 0xC4 0x8E 0xC1" (varies per entry)
4 bytes (uint32)  // config(?): "0x20 0x00 0x00 0x00" (fixed?)
4 bytes (uint32)  // size of sound data: "0xC5 0xCC 0xCB 0x70" … ③
12 bytes (uint32) // nulls (fixed)
4 bytes (uint32)  // media type: "KOVS"
4 bytes (uint32)  // ③ - 32 (0x20)
… actual data; it ends at ① + ②
```

***

## [KTSR Specification](https://zenhax.com/viewtopic.php?t=3641#p29651)
<details>
<summary>Click to expand</summary

CONTENTS IN LITTLE-ENDIAN
MAIN KTSR HEADER
```
0x00: Magic word KTSR
0x04: 0x1A487B77
0x08: 0x0100
0x0A: Console format: 0x0001 for PC, 0x0203 for PSVita
0x0C: 0x4ACAC960
0x10: 0x00
0x18: Entire file size
0x1C: Entire file size
0x20: 0x00
```

KTSR INDIVIDUAL SOUND HEADERS
STARTING AT `0x40` GOES EACH PIECE OF THE HEADER, VARIABLE SIZE THE CONTENTS OF THIS PART SEEM TO BE ALMOST EXACTLY THE SAME BETWEEN CONSOLES (EVEN WITH THE SAMPLE RATE VARIATIONS), SO THERE'S A CHANCE THERE'S NO NEED TO CHANGE THIS AREA.

FIRST SECTION
```
0x04 bytes: 0x368C88BD
0x04 bytes: Entire header size (Usually 0xF0 or 0x1E0)
(Ignore the rest of the piece)
```
CONTINUE WITH ONE PIECE OF HEADER PER FILE, THEN PROCEED TO ACTUAL SOUND FILES.

SOUND FILE:

FIRST SECTION
```
0x04 bytes: 0x70CBCCC5
0x04 bytes: Entire sound file size
0x04 bytes: Unknown variable data. Might be related with miliseconds/sound size content.
0x04 bytes: 0x00
0x04 bytes: 0x01
0x04 bytes: Pointer to the pointer to the second section, after the sound name (Variable)
0x04 bytes: Position of the sound name (Variable)
0xXX bytes: Sound name (ASCII)
0x04 bytes: Pointer to the second section (ALWAYS ALIGNED TO 0x08 BYTES)
```
SECOND SECTION
```
0x04 bytes: Unknown variable data (0xF973F26F or 0x4EBDFD41)
0x04 bytes: File size (Starting at the beginning of the block)
0x04 bytes: Unknown variable data (0xD2DB2960 or 0x09F76FDC)
0x04 bytes: 0x01. Might be the number of channels.
0x04 bytes: Unknown variable data. Usually 0x1000. Might be the block align.
0x04 bytes: Sample rate
0x04 bytes: Sample number (One file had a higher amount than the real data, another one had the exact one. Might be rounded?)
0x04 bytes: Unknown variable data. Might be related with platform (PC has 0x00, VITA has 0x0100)
0x04 bytes: 0xFFFFFFFF
0x04 bytes: Unknown variable data.
0x04 bytes: Pointer to the format identifier (Starting at the beginning of the second section, ALIGNED TO 0x08 BYTES)
0x04 bytes: Pointer to the sound contents position value (Starting at the beginning of the second section)
0x04 bytes: Pointer to the sound contents size value (Starting at the beginning of the second section)
FILL WITH 0x00 UNTIL THE NEXT PART IS ALIGNED TO 0x08 bytes
0x04 bytes: Some sort of format identifier (0x01060200 for PC, 0x00A00400 in VITA)
 - IF THE FORMAT IDENTIFIER IS FROM VITA:
 - 0x04 bytes: Bitrate information (The one found at the 0x40 position in the RIFF header of an AT9 file):
   - 0x01 byte: 0xFE
   - 0x01 byte: 
        - 0x70 = 1 channel
        - 0x74 = 2 channels
   - 0x01 byte:
        - 0x02 = 36 kbps, byte rate 4500, audio block align 96
        - 0x03 = 48 kbps, byte rate 6000, audio block align 128
        - 0x04 = 60 kbps, byte rate 7500, audio block align 160
        - 0x05 = 72 kbps, byte rate 9000, audio block align 192
        - 0x06 = 84 kbps, byte rate 10500, audio block align 224
        - 0x07 = 96 kbps, byte rate 12000, audio block align 256
        - 0x09 = 120 kbps, byte rate 15000, audio block align 320
        - 0x0B = 144 kbps, byte rate 18000, audio block align 384
        - 0x0D = 168 kbps, byte rate 21000, audio block align 448
        - 0x0E = 192 kbps, byte rate 24000, audio block align 512
   - 0x01 byte: 0xF0
0x04 bytes: Sound contents position (Starting at the beginning of the second section, ALIGNED TO 0x10 BYTES)
0x04 bytes: Sound contents size
FILL WITH 0x00 UNTIL THE NEXT PART IS ALIGNED TO 0x10 bytes
0xXX bytes: Sound contents
```
</details>