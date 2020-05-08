# Notes

#### 1. I have some confidence that the two checksums are independent of each other.
Consider the two examples:
```
         A             B                   C
#1A [8F A3 F7 05] [FA 09 20 D9] [08 05 B0 70 5D 51 20 1E]
#2A [6E A4 DE F3] [FA 09 20 D9] [08 05 B0 70 D5 D0 A0 1E]
#1B [C0 DB 0E A9] [8A DF 37 BF] [40 0A 00 B0 D5 D2 40 66]
#2B [C0 DB 0E A9] [8A DF 37 BF] [40 0A 00 B0 D5 D2 40 66]
```
A is the checksum of C, which I can calculate correctly. B is the checksum of other data that is not shown here.
I had some suspicions that B used some data from C to calculate it, particularly the last two bytes `A0 1E`. But this seems to suggest otherwise.

A converse example:
```
         A             B                   C
#1 [C0 8B FA AB] [C9 C6 6A 53] [40 0A 00 B0 D5 D2 40 16]
#2 [C0 8B FA AB] [9C AA AD 79] [40 0A 00 B0 D5 D2 40 16]
```
If the resultant data for B is changed, it does not affect A.


#### 2. Nothing additional is _added_ to checksum B.

I modified the checksum routine to reliably only return 0, by hardcoding the initial value and the bytes which are loaded. This effectively disabled the checksum by forcing all checksums to be 0.

```
      A             B                   C
[00 00 00 00] [00 00 00 00] [08 05 B0 70 D5 D0 A0 26]

Here is the RAM patch for reference:

80349070: 3C0E0000 (LUI 8F80)
80349074: 3C0F0000 (LUI 3108)
8034908C: 35EF0000 (ORI B3C1)
80349090: 35CE0000 (ORI 9F47)
803490D0: 3C180000 (LBU -> LUI)
80349130: 3C090000 (LBU -> LUI)

Or a GS code which is seems more useful:

81349072 0000 ; 4
81349076 0000 ; 2
8134908E 0000 ; 1
81349092 0000 ; 3
813490D0 3C18
81349130 3C09
```

This is significant because there was a possibility that some value was added or OR'd to B. This shows that assumption to be false. Any additional input is reliant on the output from the checksum.

However, it is clear that both checksums utilize the same checksum routine. But there seems to be some additional transformative steps applied to B.

#### 3. The unknown checksum possibly relies on state data, even if checksum A is null.

Building upon the previous lesson, it is possible to force a value to 1 instead of 0. This gives the algorithm enough input to produce a scrambled output. However, it is possible to disable the scrambling, which is ideal. 

When I NOP'd the JAL to the mixing step, it presented a problem - a contradiction to my #1 rule. It seemed that some data from C was bleeding into B. This can't be possible, could it? This was likely a bug. By patching a specific part of the jump routine, this side effect doesn't seem to occur. Although it's hard to pull off, since the GS code doesn't want to apply at first boot.

```
GS code to disable the bit scrambler output.
81012E50 0000
```

Disabling the scrambler could prove useful since most of the actual randomness is there. But that's for later.

By forcing specific initial values, it is almost always 0. However our special checksum has some observable behavior!

```
4, 2, 1, 3 (order of gs code)

Here are some sample data depending on the starting initial value

0000 0000 0000 0000 - 0000 0000
0001 0000 0000 0000 - 0000 0000 ; out of range?
0000 FFFE 0000 0000 - 0000 0000 ; out of range?
0000 0001 0000 0000 - 0800 0800
0000 0000 0001 0000 - 8100 8100
0000 0000 0000 0001 - 1000 1000
0000 0000 0000 0002 - 2001 2001
0000 0000 0000 0003 - 3001 3001
0000 0000 0000 00FF - F07F F07F
0000 0001 FFFF FFFF - 0FFF 0FFF
```

These results seem valid, unlike the previous bugged output that borrowed from area C.
But I'm not sure how useful they are.
At the very least, it seems to suggest that checksum B relies on the state data in a completely different way than checksum A. Time to see what we can do with this.

Theoretical test 1: Does the unknown algorithm merely rely on the **last value** of the state?

We start with an initial value of 0x01, re-enable the scrambler (but not byteadder), and we
get the following result:
```
[E0 C0 8D A4] [26 10 67 FD] [08 05 B0 70 D5 D0 A0 1E]
```
According to my implementation, the last value of the state is:

```
For input A:
T6: 00000001
T7: 85080050
For input B:
T6: 00000001
T7: 656CC650
```

We would want to use Input B. This translates to:

81349072 0000 ; 4
81349092 0001 ; 3
81349076 656C ; 2
8134908E C650 ; 1
813490D0 3C18
81349130 3C09
81012E50 0000

However, upon testing it, it didn't work.
```
What I had:
[E0 C0 8D A4] [26 10 67 FD] [08 05 B0 70 D5 D0 A0 1E]
What I was expecting:
[00 00 00 00] [26 10 67 FD] [08 05 B0 70 D5 D0 A0 1E]
What I got instead:
[00 00 00 00] [64 C5 64 C5] [08 05 B0 70 D5 D0 A0 1E]
[00 00 00 00] [04 00 04 00] [08 05 B0 70 D5 D0 A0 1E] 
```

This could mean two things:
1. Checksum B relies on more than just the final state value.
2. The final state value might have been modified later, by the time it was used.
   
Theoretical test #2: How does the unknown checksum react with a 0 state, but with byteadder enabled?

Using the following code re-enables the byteadder, but keeps a null initial state and disables the scrambler.
```
81349072 0000
81349092 0000
81349076 0000
8134908E 0000
81012E50 0000
```
Which gives us a result of:

```
[CB B1 9B BD] [60 55 F3 44] [08 05 B0 70 D5 D0 A0 1E]

Final state:
T6: 00000000
T7: 003BE744
```

This is not necessarily interesting on its own because final state is not empty. But what if we can force the state to 0 throughout?

We get this:

```
[00 00 8A 8C] [00 00 42 86] [08 05 B0 70 D5 D0 A0 1E]

Final state (theoretical):
T6: 00000000
T7: 00000000
```

This is interesting because according to my implementation of the algorithm, the state would be empty in this case.

So where is 42 86 coming from? One observation is that it's not cloning halfwords like in the previous test.

What we need is a way to force the checksum A to a specific value and see the effect on checksum B.




# Checksum routine

```asm
; This first routine is 100% functionally equivalent to Goldeneye 007
; and Banjo-Kazooie for that matter. It is the core checksum code only.
; I am not certain it is used in the EEPROM or MPK.

glabel func0f128f30
    addiu   $sp,$sp,-88
    lui $t6,0x8f80
    lui $t7,0x3108
    sw  $s5,0x28($sp)
    sw  $s4,0x24($sp)
    sw  $s3,0x20($sp)
    sw  $s1,0x18($sp)
    sw  $s0,0x14($sp)
    ori $t7,$t7,0xb3c1
    ori $t6,$t6,0x9f47
    sltu    $at,$a0,$a1
    or  $s5,$a1,$zero
    sw  $ra,0x2c($sp)
    sw  $s2,0x1c($sp)
    sw  $a2,0x60($sp)
    or  $a3,$a0,$zero
    or  $s1,$zero,$zero
    sw  $t6,0x48($sp)
    sw  $t7,0x4c($sp)
    or  $s3,$zero,$zero
    or  $s4,$zero,$zero
    beqz    $at,.L0f128fe0
    or  $s0,$a0,$zero
    sw  $a0,0x58($sp)
    addiu   $s2,$sp,0x48
.L0f128f94:
    lbu $t8,0x0($s0)
    lw  $t5,0x4c($sp)
    andi    $t9,$s1,0xf
    sllv    $t0,$t8,$t9
    lw  $t4,0x48($sp)
    addu    $t7,$t0,$t5
    sra $t2,$t0,0x1f
    sltu    $at,$t7,$t5
    addu    $t6,$at,$t2
    addu    $t6,$t6,$t4
    sw  $t6,0x48($sp)
    sw  $t7,0x4c($sp)
    jal func00012e1c
    or  $a0,$s2,$zero
    addiu   $s0,$s0,0x1
    addiu   $s1,$s1,0x7
    bne $s0,$s5,.L0f128f94
    xor $s3,$s3,$v0
    lw  $a3,0x58($sp)
.L0f128fe0:
    addiu   $s0,$s5,-1
    sltu    $at,$s0,$a3
    bnez    $at,.L0f12903c
    addiu   $s2,$sp,0x48
    addiu   $s5,$a3,-1
.L0f128ff4:
    lbu $t1,0x0($s0)
    lw  $t3,0x4c($sp)
    andi    $t8,$s1,0xf
    sllv    $t9,$t1,$t8
    lw  $t2,0x48($sp)
    addu    $t5,$t9,$t3
    sra $t0,$t9,0x1f
    sltu    $at,$t5,$t3
    addu    $t4,$at,$t0
    addu    $t4,$t4,$t2
    sw  $t4,0x48($sp)
    sw  $t5,0x4c($sp)
    jal func00012e1c
    or  $a0,$s2,$zero
    addiu   $s0,$s0,-1
    addiu   $s1,$s1,0x3
    bne $s0,$s5,.L0f128ff4
    xor $s4,$s4,$v0
.L0f12903c:
    lw  $t6,0x60($sp)
    sw  $s3,0x0($t6)
    sw  $s4,0x4($t6) ; t6 is final sum (u32 x 2)?
    lw  $ra,0x2c($sp)
    lw  $s5,0x28($sp)
    lw  $s4,0x24($sp)
    lw  $s3,0x20($sp)
    lw  $s2,0x1c($sp)
    lw  $s1,0x18($sp)
    lw  $s0,0x14($sp)
    jr  $ra
    addiu   $sp,$sp,0x58

; This is an almost identical copy of the above routine.
; It's only difference is in the final step, where it seems to
; something with T6 and T8 in regards to S3 and S4.

glabel func0f12906c
    addiu   $sp,$sp,-88
    lui $t6,0x8f80
    lui $t7,0x3108
    sw  $s5,0x28($sp)
    sw  $s4,0x24($sp)
    sw  $s3,0x20($sp)
    sw  $s1,0x18($sp)
    sw  $s0,0x14($sp)
    ori $t7,$t7,0xb3c1
    ori $t6,$t6,0x9f47
    sltu    $at,$a0,$a1
    or  $s5,$a1,$zero
    sw  $ra,0x2c($sp)
    sw  $s2,0x1c($sp)
    sw  $a2,0x60($sp)
    or  $a3,$a0,$zero
    or  $s1,$zero,$zero
    sw  $t6,0x48($sp)
    sw  $t7,0x4c($sp)
    or  $s3,$zero,$zero
    or  $s4,$zero,$zero
    beqz    $at,.L0f12911c
    or  $s0,$a0,$zero
    sw  $a0,0x58($sp)
    addiu   $s2,$sp,0x48
.L0f1290d0:
    lbu $t8,0x0($s0)
    lw  $t5,0x4c($sp)
    andi    $t9,$s1,0xf
    sllv    $t0,$t8,$t9
    lw  $t4,0x48($sp)
    addu    $t7,$t0,$t5
    sra $t2,$t0,0x1f
    sltu    $at,$t7,$t5
    addu    $t6,$at,$t2
    addu    $t6,$t6,$t4
    sw  $t6,0x48($sp)
    sw  $t7,0x4c($sp)
    jal func00012e1c
    or  $a0,$s2,$zero
    addiu   $s0,$s0,0x1
    addiu   $s1,$s1,0x7
    bne $s0,$s5,.L0f1290d0
    xor $s3,$s3,$v0
    lw  $a3,0x58($sp)
.L0f12911c:
    addiu   $s0,$s5,-1
    sltu    $at,$s0,$a3
    bnez    $at,.L0f129178
    addiu   $s2,$sp,0x48
    addiu   $s5,$a3,-1
.L0f129130:
    lbu $t1,0x0($s0)
    lw  $t3,0x4c($sp)
    andi    $t8,$s1,0xf
    sllv    $t9,$t1,$t8
    lw  $t2,0x48($sp)
    addu    $t5,$t9,$t3
    sra $t0,$t9,0x1f
    sltu    $at,$t5,$t3
    addu    $t4,$at,$t0
    addu    $t4,$t4,$t2
    sw  $t4,0x48($sp)
    sw  $t5,0x4c($sp)
    jal func00012e1c
    or  $a0,$s2,$zero
    addiu   $s0,$s0,-1
    addiu   $s1,$s1,0x3
    bne $s0,$s5,.L0f129130
    xor $s4,$s4,$v0
.L0f129178:
    lw  $t7,0x60($sp)  ;dif|
    or  $t6,$s3,$zero  ;dif|
    or  $t8,$s4,$zero  ;dif| t7 is the final sum?
    sh  $t6,0x0($t7)   ;dif| Store_HalfWord - (u16)(t7 + offset) = t6
    sh  $t8,0x2($t7)   ;dif| Store_HalfWord - (u16)(t7 + offset) = t8
    lw  $ra,0x2c($sp)
    lw  $s5,0x28($sp)
    lw  $s4,0x24($sp)
    lw  $s3,0x20($sp)
    lw  $s2,0x1c($sp)
    lw  $s1,0x18($sp)
    lw  $s0,0x14($sp)
    jr  $ra
    addiu   $sp,$sp,0x58

; This is the mixing function. It is shared between both above copies.
; It functionally equivalent to both Goldeneye 007 and Banjo-Kazooie.
; Note: This came from a different C file and merged here.

glabel func00012e1c
    ld  $a3,0x0($a0)
    dsll32  $a2,$a3,0x1f
    dsll    $a1,$a3,0x1f
    dsrl    $a2,$a2,0x1f
    dsrl32  $a1,$a1,0x0
    dsll32  $a3,$a3,0xc
    or  $a2,$a2,$a1
    dsrl32  $a3,$a3,0x0
    xor $a2,$a2,$a3
    dsrl    $a3,$a2,0x14
    andi    $a3,$a3,0xfff
    xor $a3,$a3,$a2
    dsll32  $v0,$a3,0x0
    sd  $a3,0x0($a0)
    jr  $ra
    dsra32  $v0,$v0,0x0
    sll $zero,$zero,0x0

; This is other stuff that was on the original C file, that I am unsure of.

; the hell is this?
glabel func0f1291b0
    lui $a0,0x8008
    ld  $a0,-0x1c40($a0)
    lui $at,0x8008
    dsll32  $a2,$a0,0x1f
    dsll    $a1,$a0,0x1f
    dsrl    $a2,$a2,0x1f
    dsrl32  $a1,$a1,0x0
    dsll32  $a0,$a0,0xc
    or  $a2,$a2,$a1
    dsrl32  $a0,$a0,0x0
    xor $a2,$a2,$a0
    dsrl    $a0,$a2,0x14
    andi    $a0,$a0,0xfff
    xor $a0,$a0,$a2
    dsll32  $v0,$a0,0x0
    sd  $a0,-0x1c40($at)
    jr  $ra
    dsra32  $v0,$v0,0x0

; the hell is this too?
glabel func0f1291f8
    daddiu  $a0,$a0,0x1
    lui $at,0x8008
    sd  $a0,-0x1c40($at)
    jr  $ra
    addiu   $a0,$zero,0x0
    sll $zero,$zero,0x0
```