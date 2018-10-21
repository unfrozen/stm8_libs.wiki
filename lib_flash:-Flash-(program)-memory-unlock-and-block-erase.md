It is easy to unlock the flash memory and write to it. But if you want to erase a large block, you want to use the "block erase" feature to erase 64 (stm8s103) or 128 (stm8s105) bytes at a time. And that is no fun because the block erase MUST be done while executing from RAM. This library moves the block erase code into RAM to do that. It also has a flash_clear() function to clear any range of flash, using block erase when possible.
```c
void flash_init(void); /* needed for block erase in RAM */
char flash_unlock(void); /* Unlock the Flash for writing */
void flash_lock(void); /* Lock Flash after writing */

#define FLASH_BLOCK_ERASE /* comment out to save setup and 30 bytes of RAM */

char flash_erase(char *); /* Erase FLASH block (64 or 128 bytes) */
char flash_clear(char *, int); /* Clear range of Flash memory */
```
Notes: The block erase disables interrupts until complete. 
The block size FLASH_BLOCK is defined in the main header file.