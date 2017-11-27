## FormatType

## FormatType
Currently, msgpackstream supports all format types in msgpack official specification as of Sep 18 2017:

```python
   class FormatType(Enum):
    
    POS_FIXINT = Format(0x00 , 0x80) #(formatcode, mask)
    NEG_FIXINT = Format(0xE0 , 0xE0)
    
    FIXMAP = Format(0x80 , 0xF0)
    FIXARRAY = Format(0x90 , 0xF0)
    FIXSTR = Format(0xA0 , 0xE0)
    
    NIL = Format(0xC0 , 0xFF)
    NEVER_USED = Format(0xC1 , 0xFF)
    
    FALSE = Format(0xC2 , 0xFF)
    TRUE = Format(0xC3 , 0xFF)
    
    BIN_8 = Format(0xC4 , 0xFF)
    BIN_16 = Format(0xC5 , 0xFF)
    BIN_32 = Format(0xC6 , 0xFF)
    
    EXT_8 = Format(0xC7 , 0xFF)
    EXT_16 = Format(0xC8 , 0xFF)
    EXT_32 = Format(0xC9 , 0xFF)
    
    
    FLOAT_32 = Format(0xCA , 0xFF)
    FLOAT_64 = Format(0xCB , 0xFF)
    
    UINT_8 = Format(0xCC , 0xFF)
    UINT_16 = Format(0xCD , 0xFF)
    UINT_32 = Format(0xCE , 0xFF)
    UINT_64 = Format(0xCF , 0xFF)
    
    INT_8 = Format(0xD0 , 0xFF)
    INT_16 = Format(0xD1 , 0xFF)
    INT_32 = Format(0xD2 , 0xFF)
    INT_64 = Format(0xD3 , 0xFF)
    
    FIXEXT_1 = Format(0xD4 , 0xFF)
    FIXEXT_2 = Format(0xD5 , 0xFF)
    FIXEXT_4 = Format(0xD6 , 0xFF)
    FIXEXT_8 = Format(0xD7 , 0xFF)
    FIXEXT_16 = Format(0xD8 , 0xFF)
    
    STR_8 = Format(0xD9 , 0xFF)
    STR_16 = Format(0xDA , 0xFF)
    STR_32 = Format(0xDB , 0xFF)
    
    ARRAY_16 = Format(0xDC , 0xFF)
    ARRAY_32 = Format(0xDD , 0xFF)
    
    MAP_16 = Format(0xDE , 0xFF)
    MAP_32 = Format(0xDF , 0xFF)
```