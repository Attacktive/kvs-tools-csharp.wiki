# KTSR Header
Based on [the document](http://wiki.xentax.com/index.php/Koei_Tecmo_Audio_SRSA_SRST)

## Header Chunk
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


## Entries (per "source")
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