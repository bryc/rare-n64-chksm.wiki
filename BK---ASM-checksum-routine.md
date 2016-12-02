# Register definitions (during checksum calc):
```
V1: Usually contains the checksum to compare to.
SP: TODO
S0: Address to load byte from (e.g. `80283400`: First byte of Global data)
S5: Final address (Continue loop if S0 < S5). (S5 - 1) is the last byte to be used.
T8: Loaded Byte value



Other shit:
8033C050: XOR T8, T6, T7
8033C054: BEQ V1, T8, 0x8033C068 ; (V1 == T8) basically checking if the calculated checksum equals the stored one!

 

```




Others
`8025C20C`, `8025C1B0`

# First Loop (Banjo Kazooie)
Load byte unsigned
```nasm
    8025C164:    LBU        T8, 0x0000 (S0)   ; t8 = byte[i]
    8025C168:    LW         T5, 0x004C (SP)   
    8025C16C:    ANDI       T9, S1, 0x000F    ; t9 = s1 & 0xF
    8025C170:    SLLV       T0, T8, T9        ; t0 = t8 << t9
    8025C174:    LW         T4, 0x0048 (SP)   
    8025C178:    ADDU       T7, T0, T5        
    8025C17C:    SRA        T2, T0, 0x1F      
    8025C180:    SLTU       AT, T7, T5        
    8025C184:    ADDU       T6, AT, T2        
    8025C188:    ADDU       T6, T6, T4        
    8025C18C:    SW         T6, 0x0048 (SP)   
    8025C190:    SW         T7, 0x004C (SP)   
    8025C194:    JAL        0x8025C29C     
    8025C198:    OR         A0, S2, R0   
```
The Algorithm (Bit shifting, XOR etc)
```asm
    8025C29C:    LD         A3, 0x0000 (A0)   
    8025C2A0:    DSLL32     A2, A3, 0x1F      
    8025C2A4:    DSLL       A1, A3, 0x1F      
    8025C2A8:    DSRL       A2, A2, 0x1F      
    8025C2AC:    DSRL32     A1, A1, 0x0       
    8025C2B0:    DSLL32     A3, A3, 0xC       
    8025C2B4:    OR         A2, A2, A1        
    8025C2B8:    DSRL32     A3, A3, 0x0       
    8025C2BC:    XOR        A2, A2, A3        
    8025C2C0:    DSRL       A3, A2, 0x14      
    8025C2C4:    ANDI       A3, A3, 0x0FFF    
    8025C2C8:    XOR        A3, A3, A2        
    8025C2CC:    DSLL32     V0, A3, 0x0       
    8025C2D0:    SD         A3, 0x0000 (A0)   
    8025C2D4:    JR         RA                   ; Jump value: 8025C19C
    8025C2D8:    DSRA32     V0, V0, 0x0
```
Jumps back to increase counters, then continue loop
```asm
    8025C19C:    ADDIU      S0, S0, 0x0001      ; Increase byte address by +1
    8025C1A0:    ADDIU      S1, S1, 0x0007      
    8025C1A4:    BNE        S0, S5, 0x8025C164  
    8025C1A8:    XOR        S3, S3, V0
```

# Second Loop

Load byte unsigned
```asm
    8025C1C4:    LBU        T1, 0x0000 (S0)   ; t1 = byte[i]
    8025C1C8:    LW         T3, 0x004C (SP)  
    8025C1CC:    ANDI       T8, S1, 0x000F    ; t8 = s1 & 0xF
    8025C1D0:    SLLV       T9, T1, T8        ; t9 = t1 << t8
    8025C1D4:    LW         T2, 0x0048 (SP)
    8025C1D8:    ADDU       T5, T9, T3
    8025C1DC:    SRA        T0, T9, 0x1F
    8025C1E0:    SLTU       AT, T5, T3
    8025C1E4:    ADDU       T4, AT, T0
    8025C1E8:    ADDU       T4, T4, T2
    8025C1EC:    SW         T4, 0x0048 (SP)
    8025C1F0:    SW         T5, 0x004C (SP)
    8025C1F4:    JAL        0x8025C29C
    8025C1F8:    OR         A0, S2, R0
```
_Same algorithm as before_
```asm
    8025C29C:    LD         A3, 0x0000 (A0)
    8025C2A0:    DSLL32     A2, A3, 0x1F
    8025C2A4:    DSLL       A1, A3, 0x1F
    8025C2A8:    DSRL       A2, A2, 0x1F
    8025C2AC:    DSRL32     A1, A1, 0x0
    8025C2B0:    DSLL32     A3, A3, 0xC
    8025C2B4:    OR         A2, A2, A1
    8025C2B8:    DSRL32     A3, A3, 0x0
    8025C2BC:    XOR        A2, A2, A3
    8025C2C0:    DSRL       A3, A2, 0x14
    8025C2C4:    ANDI       A3, A3, 0x0FFF
    8025C2C8:    XOR        A3, A3, A2
    8025C2CC:    DSLL32     V0, A3, 0x0
    8025C2D0:    SD         A3, 0x0000 (A0)
    8025C2D4:    JR         RA                   ; Jump value is different now; 8025C1FC
    8025C2D8:    DSRA32     V0, V0, 0x0
```
In the second loop, one counter decreases by 1, the other increases by 3
```asm
    8025C1FC:    ADDIU      S0, S0, 0xFFFF     ; -1
    8025C200:    ADDIU      S1, S1, 0x0003
    8025C204:    BNE        S0, S5, 0x8025C1C4
    8025C208:    XOR        S4, S4, V0
```