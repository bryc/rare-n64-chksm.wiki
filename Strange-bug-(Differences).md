**Edit:** I was able to run these algorithms in parallel against random data, searching for mismatches. Fed the data into the actual game and determined that **Version #1** is correct. The `AND` should occur after the addition.

**Assume the data:**
```c
    unsigned long long value = 0x13108B3C1;
    unsigned int carry = 1;
    unsigned char bytes[] = {
     0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0xCC,
     0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0x0C
    };
```

Unlike most combinations of the `bytes[]` array, these input bytes seem to trip up the algorithm depending on where the `AND 0x1FFFFFFFF` operation occurs.  These discrepancies are rare and are considered an edge case. Typically all of the versions below result in the same checksum.  

### Version 1

```c
int algo(void)
{
    value = (value) + (data[bp] << (sd & 0x0F));  // 1. printf value
    value = value & 0x1FFFFFFFF;
    value2 = ((value >> 1) | (value << 32)) ^ (value << 44) >> 32;  // 2. printf value2
    carry = value & 0x01;
    value = value2 ^ (value2 >> 20) & 0x0FFF; // 3. printf value
    checksum = (value ^ checksum);  // 4. checksum
}          
```
The checksum is `19A5AE0C`

The error occurs much later in the loop:

```
1. 00000000519D730F
2. 519D730FFFFE4987
3. 519D730FFFFE4678
4. 4EC24B0F83D1DDBA

1. 0000000 0 0004A678  ; notice difference
2. 0004A67 8 4A65D33C
3. 0004A67 8 4A65D79A
4. 4EC6ED7 7 C9B40A20
```

### Version 2

```c
int algo(void)
{
    value = (value & 0x1FFFFFFFF) + (data[bp] << (sd & 0x0F));
    value2 = ((value >> 1) | (value << 32)) ^ (value << 44) >> 32;  // 2. printf value2
    carry = value & 0x01;
    value = value2 ^ (value2 >> 20) & 0x0FFF; // 3. printf value
    checksum = (value ^ checksum);  // 4. checksum
}
```
The checksum is `D1A4E188`

The error occurs much later in the loop:

```
1. 00000000519D730F
2. 519D730FFFFE4987
3. 519D730FFFFE4678
4. 4EC24B0F83D1DDBA

1. 0000000 2 0004A678  ; notice difference
2. 0004A67 9 4A65D33C
3. 0004A67 9 4A65D79A
4. 4EC6ED7 6 C9B40A20
```

### 32-bit version

The 32-bit version of the algorithm, like the previous two, seems to work 99% of the time. However, the 32-bit version of the algorithm has its own issue in this case.

**The value of `value` must change (still using the above byte array):**
```c
    unsigned int value = 0x3108B3C1;
```

```c
int algo(void)
{
    value = (value & 0x1FFFFFFFF) + (data[bp] << (sd & 0x0F));
    value2 = ((value >> 1) | (carry << 31)) ^ (value & 0x0FFFFF) << 12;
    carry = value & 0x01;
    value = value2 ^ (value2 >> 20) & 0x0FFF;
    checksum = (value ^ checksum);
}
```

```
1. 00000000519D730F
2. 00000000FFFE4987
3. 00000000FFFE4678
4. 0000000083D1DDBA

1. 00000000 0 004A678  ; same as Version 1
2. 00000000 C A65D33C  ; bit 0x80000000 is set here, which doesn't happen in previous
3. 00000000 C A65DF9A
4. 00000000 4 9B40220
```

### Re-implementation of the original ASM algo

When I have time.

Start from scratch and re-implement the algo from the raw ASM. Should shed some light on which is more correct. 





### original code so i don't lose it

```c
#include <stdio.h>

unsigned long long value    = 0x13108B3C1;
unsigned long long value2   = 0;
unsigned long long checksum = 0;
unsigned int carry = 1;
int bp    = 0;
int sd    = 0;

unsigned char data[] = {
 0xF4, 0x48, 0x72, 0xD2, 0xE7, 0xD2, 0xFE, 0xB7, 0xCB, 0xBD, 0x7E, 0xDB,
 0x31, 0xA4, 0x13, 0xF8, 0xB7, 0xB6, 0xA3, 0xFA, 0x8C, 0x76, 0x3F, 0x4E,
 0x95, 0x60, 0x77, 0x53
};

int algo(void)
{
    value    = (value) + (data[bp] << (sd & 0x0F)) & 0x1FFFFFFFF;
    value2   = (value >> 1 | value << 32) ^ (value << 44) >> 32;
    carry    = value & 0x01;
    value    = value2 ^ (value2 >> 20) & 0x0FFF;
    checksum = value ^ checksum;
}

int main(void)
{ 
    for(; bp < sizeof(data); bp++, sd += 7)
        algo();
    bp--;
    for(; bp >= 0; bp--, sd += 3)
        algo();

    printf("%08X", checksum);
    return 0;
}
```