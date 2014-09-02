The initial checksum value is hardcoded and loaded like so:

```asm
8025C104 LUI     T6, 0x8F80
8025C108 LUI     T7, 0x3108
...
8025C120 ORI     T7, T7, 0xB3C1   ; hello 0x3108B3C1!
8025C124 ORI     T6, T6, 0x9F47   
```

Technically both of these come together to form 8F809F47 3108B3C1. But I have found that 3108B3C1 is the only part being used.


```asm
8025C148 SW    T7, 0x004C (SP)   ; save 3108B3C1 to T7

31080000
3108B3C1