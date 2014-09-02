Memory addresses accessed by the algorithm
```
0x8002D700 - 0x8002D778 - 120 B   # 3
`
0x8023D780 - 0x8023D7F8 - 120 B   # 4   and 7?    - polls a lot!
`
0x80283400 - 0x8028341C - 28 B    # 5   and 6?  - this is where the global 32 byte data section of EEPROM is.



0x80383D20 - 0x80383D94 - 116 B     # MAIN MENU INIT #1    3 times
0x80383D98 - 0x80383E0C - 116 B     # MAIN MENU INIT #2    3 times
0x80383E10 - 0x80383E84 - 116 B     # MAIN MENU INIT #3    3 times
0x80383E88 - 0x80383EFC - 116 B
^ upon selecting Game #1... same goes for Game #2... "Selected" game slot?.. AND Game #3 --- FOUR TIMES then D94.... E0C... but NOT E84 (I picked game 3)

When saving the game... D94.. E84 then E84 again... then E84 again.. then D94



0x803A5C00 - 0x803A5C78 - 120   # 2
0x803FFF00 - 0x803FFF78 - 120   # 1  first area accessed on boot
```