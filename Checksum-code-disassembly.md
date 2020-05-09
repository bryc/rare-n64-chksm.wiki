This is my own full disassembly of the checksum code, verified on all four games known to use it (BK, BT, GE, PD).

Note a discrepancy regarding `or a,b,c` vs `move a,b`. Apparently they are equivalent, but `move` may not be the correct interpretation. Not sure.

```asm
; mixing_step is the "mixing function". it is exactly the same in each game.
; it also seems to be used as a PRNG (for randomness) in some situations.
; it is usually located in a different place. here are the JAL physical pointers:
; 0x0025c29c - banjo-kazooie
; 0x001168ac - banjo-tooie
; 0x00012e1c - perfect dark
; 0x0000a4ac - goldeneye

mixing_step:
    ld     a3,0(a0)
    dsll32 a2,a3,0x1f
    dsll   a1,a3,0x1f
    dsrl   a2,a2,0x1f
    dsrl32 a1,a1,0x0
    dsll32 a3,a3,0xc
    or     a2,a2,a1
    dsrl32 a3,a3,0x0
    xor    a2,a2,a3
    dsrl   a3,a2,0x14
    andi   a3,a3,0xfff
    xor    a3,a3,a2
    dsll32 v0,a3,0x0
    sd     a3,0(a0)
    jr     ra
    dsra32 v0,v0,0x0
    nop

; the rest of the code is tightly contained together.
; i've added the labels but left the branch offsets alone.

checksum_initialize:
    addiu sp,sp,-88
    lui   t6,0x8f80
    lui   t7,0x3108
    sw    s5,40(sp)
    sw    s4,36(sp)
    sw    s3,32(sp)
    sw    s1,24(sp)
    sw    s0,20(sp)
    ori   t7,t7,0xb3c1
    ori   t6,t6,0x9f47
    sltu  at,a0,a1
    move  s5,a1
    sw    ra,44(sp)
    sw    s2,28(sp)
    sw    a2,96(sp)
    move  a3,a0
    move  s1,zero
    sw    t6,72(sp)
    sw    t7,76(sp)
    move  s3,zero
    move  s4,zero
    beqz  at,0x000000b0
    move  s0,a0
    sw    a0,88(sp)
    addiu s2,sp,72
checksum_combine:
    lbu   t8,0(s0)
    lw    t5,76(sp)
    andi  t9,s1,0xf
    sllv  t0,t8,t9
    lw    t4,72(sp)
    addu  t7,t0,t5
    sra   t2,t0,0x1f
    sltu  at,t7,t5
    addu  t6,at,t2
    addu  t6,t6,t4
    sw    t6,72(sp)
    sw    t7,76(sp)
    jal   mixing_step
    move  a0,s2
    addiu s0,s0,1
    addiu s1,s1,7
    bne   s0,s5,0x00000064
    xor   s3,s3,v0
    lw    a3,88(sp)
checksum_loop_shift:
    addiu s0,s5,-1
    sltu  at,s0,a3
    bnez  at,0x0000010c
    addiu s2,sp,72
    addiu s5,a3,-1
checksum_combine_reverse:
    lbu   t1,0(s0)
    lw    t3,76(sp)
    andi  t8,s1,0xf
    sllv  t9,t1,t8
    lw    t2,72(sp)
    addu  t5,t9,t3
    sra   t0,t9,0x1f
    sltu  at,t5,t3
    addu  t4,at,t0
    addu  t4,t4,t2
    sw    t4,72(sp)
    sw    t5,76(sp)
    jal   mixing_step
    move  a0,s2
    addiu s0,s0,-1
    addiu s1,s1,3
    bne   s0,s5,0x000000c4
    xor   s4,s4,v0
checksum_save:
    lw    t6,96(sp)
    sw    s3,0(t6) ; goldeneye and banjo-tooie use
    sw    s4,4(t6) ; s3 and s4 raw as a u64 value
    lw    ra,44(sp)
    lw    s5,40(sp)
    lw    s4,36(sp)
    lw    s3,32(sp)
    lw    s2,28(sp)
    lw    s1,24(sp)
    lw    s0,20(sp)
    jr    ra
    addiu sp,sp,88

; all four games use this exact code.
; banjo-kazooie xors s3 and s4 together, at an unknown later point.

; however perfect dark has a slight difference in checksum_save,
; which might explain its required post-processing step.

checksum_save:
    lw    t7,96(sp) ; <- lw    t6,96(sp)
    move  t6,s3     ; <- sw    s3,0(t6)
    move  t8,s4     ; <- sw    s4,4(t6)
    sh    t6,0(t7)  ; new addition
    sh    t8,2(t7)  ; new addition
    lw    ra,44(sp)
    lw    s5,40(sp)
    lw    s4,36(sp)
    lw    s3,32(sp)
    lw    s2,28(sp)
    lw    s1,24(sp)
    lw    s0,20(sp)
    jr    ra
    addiu sp,sp,88

; and the raw machine code values, including the unused Perfect Dark code:

Kazooie  | Tooie    | Goldneye | PDunused | PDused   | mix_step
---------+----------+----------+----------+----------+---------
27bdffa8 | 27bdffa8 | 27bdffa8 | 27bdffa8 | 27bdffa8 | dc870000
3c0e8f80 | 3c0e8f80 | 3c0e8f80 | 3c0e8f80 | 3c0e8f80 | 000737fc
3c0f3108 | 3c0f3108 | 3c0f3108 | 3c0f3108 | 3c0f3108 | 00072ff8
afb50028 | afb50028 | afb50028 | afb50028 | afb50028 | 000637fa
afb40024 | afb40024 | afb40024 | afb40024 | afb40024 | 0005283e
afb30020 | afb30020 | afb30020 | afb30020 | afb30020 | 00073b3c
afb10018 | afb10018 | afb10018 | afb10018 | afb10018 | 00c53025
afb00014 | afb00014 | afb00014 | afb00014 | afb00014 | 0007383e
35efb3c1 | 35efb3c1 | 35efb3c1 | 35efb3c1 | 35efb3c1 | 00c73026
35ce9f47 | 35ce9f47 | 35ce9f47 | 35ce9f47 | 35ce9f47 | 00063d3a
0085082b | 0085082b | 0085082b | 0085082b | 0085082b | 30e70fff
00a0a825 | 00a0a825 | 00a0a825 | 00a0a825 | 00a0a825 | 00e63826
afbf002c | afbf002c | afbf002c | afbf002c | afbf002c | 0007103c
afb2001c | afb2001c | afb2001c | afb2001c | afb2001c | fc870000
afa60060 | afa60060 | afa60060 | afa60060 | afa60060 | 03e00008
00803825 | 00803825 | 00803825 | 00803825 | 00803825 | 0002103f
00008825 | 00008825 | 00008825 | 00008825 | 00008825 | 00000000
afae0048 | afae0048 | afae0048 | afae0048 | afae0048
afaf004c | afaf004c | afaf004c | afaf004c | afaf004c
00009825 | 00009825 | 00009825 | 00009825 | 00009825
0000a025 | 0000a025 | 0000a025 | 0000a025 | 0000a025
10200016 | 10200016 | 10200016 | 10200016 | 10200016
00808025 | 00808025 | 00808025 | 00808025 | 00808025
afa40058 | afa40058 | afa40058 | afa40058 | afa40058
27b20048 | 27b20048 | 27b20048 | 27b20048 | 27b20048
92180000 | 92180000 | 92180000 | 92180000 | 92180000
8fad004c | 8fad004c | 8fad004c | 8fad004c | 8fad004c
3239000f | 3239000f | 3239000f | 3239000f | 3239000f
03384004 | 03384004 | 03384004 | 03384004 | 03384004
8fac0048 | 8fac0048 | 8fac0048 | 8fac0048 | 8fac0048
010d7821 | 010d7821 | 010d7821 | 010d7821 | 010d7821
000857c3 | 000857c3 | 000857c3 | 000857c3 | 000857c3
01ed082b | 01ed082b | 01ed082b | 01ed082b | 01ed082b
002a7021 | 002a7021 | 002a7021 | 002a7021 | 002a7021
01cc7021 | 01cc7021 | 01cc7021 | 01cc7021 | 01cc7021
afae0048 | afae0048 | afae0048 | afae0048 | afae0048
afaf004c | afaf004c | afaf004c | afaf004c | afaf004c
0c0970a7 | 0c045a2b | 0c00292b | 0c004b87 | 0c004b87
02402025 | 02402025 | 02402025 | 02402025 | 02402025
26100001 | 26100001 | 26100001 | 26100001 | 26100001
26310007 | 26310007 | 26310007 | 26310007 | 26310007
1615ffef | 1615ffef | 1615ffef | 1615ffef | 1615ffef
02629826 | 02629826 | 02629826 | 02629826 | 02629826
8fa70058 | 8fa70058 | 8fa70058 | 8fa70058 | 8fa70058
26b0ffff | 26b0ffff | 26b0ffff | 26b0ffff | 26b0ffff
0207082b | 0207082b | 0207082b | 0207082b | 0207082b
14200014 | 14200014 | 14200014 | 14200014 | 14200014
27b20048 | 27b20048 | 27b20048 | 27b20048 | 27b20048
24f5ffff | 24f5ffff | 24f5ffff | 24f5ffff | 24f5ffff
92090000 | 92090000 | 92090000 | 92090000 | 92090000
8fab004c | 8fab004c | 8fab004c | 8fab004c | 8fab004c
3238000f | 3238000f | 3238000f | 3238000f | 3238000f
0309c804 | 0309c804 | 0309c804 | 0309c804 | 0309c804
8faa0048 | 8faa0048 | 8faa0048 | 8faa0048 | 8faa0048
032b6821 | 032b6821 | 032b6821 | 032b6821 | 032b6821
001947c3 | 001947c3 | 001947c3 | 001947c3 | 001947c3
01ab082b | 01ab082b | 01ab082b | 01ab082b | 01ab082b
00286021 | 00286021 | 00286021 | 00286021 | 00286021
018a6021 | 018a6021 | 018a6021 | 018a6021 | 018a6021
afac0048 | afac0048 | afac0048 | afac0048 | afac0048
afad004c | afad004c | afad004c | afad004c | afad004c
0c0970a7 | 0c045a2b | 0c00292b | 0c004b87 | 0c004b87
02402025 | 02402025 | 02402025 | 02402025 | 02402025
2610ffff | 2610ffff | 2610ffff | 2610ffff | 2610ffff
26310003 | 26310003 | 26310003 | 26310003 | 26310003
1615ffef | 1615ffef | 1615ffef | 1615ffef | 1615ffef
0282a026 | 0282a026 | 0282a026 | 0282a026 | 0282a026
8fae0060 | 8fae0060 | 8fae0060 | 8fae0060 | 8faf0060
add30000 | add30000 | add30000 | add30000 | 02607025
add40004 | add40004 | add40004 | add40004 | 0280c025
8fbf002c | 8fbf002c | 8fbf002c | 8fbf002c | a5ee0000
8fb50028 | 8fb50028 | 8fb50028 | 8fb50028 | a5f80002
8fb40024 | 8fb40024 | 8fb40024 | 8fb40024 | 8fbf002c
8fb30020 | 8fb30020 | 8fb30020 | 8fb30020 | 8fb50028
8fb2001c | 8fb2001c | 8fb2001c | 8fb2001c | 8fb40024
8fb10018 | 8fb10018 | 8fb10018 | 8fb10018 | 8fb30020
8fb00014 | 8fb00014 | 8fb00014 | 8fb00014 | 8fb2001c
03e00008 | 03e00008 | 03e00008 | 03e00008 | 8fb10018
27bd0058 | 27bd0058 | 27bd0058 | 27bd0058 | 8fb00014
                                          | 03e00008
                                          | 27bd0058
```