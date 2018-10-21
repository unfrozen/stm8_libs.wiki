This is very simple. Your project may have libraries that need to write to EEPROM. Instead of copying code, just use this tiny library, it's only 23 bytes!
```c
char eeprom_unlock(void); /* zero = fail */
void eeprom_lock(void);
```
