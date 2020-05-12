This is outdated info and probably incorrect due to hacking actually fudging the results. Only posting to get my notes all in order. So, disregard it.


These are the golden rules (or hints) regarding Checksum B.

# Golden Hint #1
### *Checksum B* relies on the same known checksum code as *Checksum A*
This should be obvious, but it is important to rule out any secondary algorithms. There are two copies of the checksum routine. The first copy matches **Goldeneye 007** perfectly. The second is slightly modified near the end, and is responsible for both *Checksum A* and *Checksum B*.

# Golden Hint #2
### The two checksums are independent of each other

I am 99.9% confident that **Checksum B** doesn't incorporate results from **Checksum A** into its calculation or vice versa. Which was definitely a possibility. Here is the evidence.

```
      A             B                   C
[8F A3 F7 05] [FA 09 20 D9] [08 05 B0 70 5D 51 20 1E] PD 1.0 initial EEPROM
[6E A4 DE F3] [FA 09 20 D9] [08 05 B0 70 D5 D0 A0 1E] PD 1.1 initial EEPROM
```
Using Nemu64, I quickly found differences in the first 16 bytes between PD 1.0 and PD 1.1 ROMs. **C** represents the input data that produces **A**. Since **C** is different, we can expect two different **A** values, which we do. **B** is same, and the data whch produces **B** is also the same. So neither **C** nor **A** have an influence on the value of **B**.

```
      A             B                   C
[C0 8B FA AB] [C9 C6 6A 53] [40 0A 00 B0 D5 D2 40 16]
[C0 8B FA AB] [9C AA AD 79] [40 0A 00 B0 D5 D2 40 16]
```
And here is the converse example. The input data for **B** differs, and so **B** also differs, and these differences do not affect **A** (which I already knew, since A is solvable by my current implementation).

The rational behind this: I had some suspicions that **B** used some data from **C** to calculate it, particularly the last two bytes `A0 1E`. Or that somehow **A** was used to produce **B**. But these findings seem to suggest otherwise.

