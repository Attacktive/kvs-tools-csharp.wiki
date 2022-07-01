Based on [the document](http://wiki.xentax.com/index.php/Koei_Tecmo_Audio_SRSA_SRST)

# KTSR Header

```
// header chunk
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


// entries
num_of_entries *
{
   4 bytes (uint32) - entry type   // "0x09 0xD4 0xF4 0x15" - config?
                                   // "0x61 0x72 0xDB 0xA8" - padding
                                   // "0xC9 0xC4 0x8E 0xC1" - unknown
                                   // "0xA9 0xD2 0x3B 0xF1" - config?
                                   // "0xC5 0xCC 0xCB 0x70" - sound data
                                   // "0xBD 0x88 0x8C 0x36" - config?
   4 bytes (uint32) - entry size
   x bytes - entry data
}