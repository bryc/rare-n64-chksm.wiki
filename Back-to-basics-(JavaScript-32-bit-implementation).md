The checksum of one byte `0xFD` is `0x19B99735`.
The simple JS code below calculates this checksum without a loop, and with only bare requirements.

```c
    /*
    value   += byteArray[i] << (sd & 0xF);
    value2   = (value >>> 1 | carry << 31) ^ (value & 0xFFFFF) << 12;
    carry    = value & 0x1;
    value    = value2 ^ (value2 >> 20) & 0xFFF;
    checksum = value ^ checksum;
    */

    var INPUT    = 0xFD;
    var VALUE    = 0x3108B3C1;
    var SHIFT    = 0;
    var CHECKSUM = 0;
    var CARRY    = 1;
    
    function doit()
    {
        VALUE   += INPUT << SHIFT;
        var a    = (VALUE & 0xFFFFF)  <<  12;
        var b    = (VALUE >> 1)  |  (CARRY << 31);
        CARRY    = VALUE  &  1;
        var NEW_VALUE = a  ^  b;
        var c    = (NEW_VALUE >> 20)  &  0xFFF;
        VALUE    = NEW_VALUE  ^  c;
        CHECKSUM = VALUE  ^  CHECKSUM;
    }
    
    doit();
    SHIFT += 7;
    doit();
    
    // Display result
    console.log( (CHECKSUM >>> 0).toString(16).toUpperCase()  );
```

Because the arithmetic here is 32-bit and not 64-bit there are some issues that result in an incorrect checksum. 

*** Explain further here ***