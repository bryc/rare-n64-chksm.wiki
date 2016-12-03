

**A quick test for debuggers:**

**Environment:** With the EEPROM already initialized (without starting a file), we can catch an instance where the algorithm attempts to validate the stored checksum `32C9A1E6` in the EEPROM.

**Set breakpoint on:**
`8033C040`: `V1` will contain `32C9A1E6`

**Project64d**

![](http://i.imgur.com/kLZpL5Q.png)

**Nemu64**

![](http://i.imgur.com/WaqTFOY.png)

_Note: T8 loads the current byte_