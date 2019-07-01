This library is the starting point to pull board specific code out of the main code. Right now, it covers the two most common STM8S boards sold on eBay. The STM8S103F3 boards have the 20 pin CPU and use the internal 16mhz oscillator. The STM8S105K4 boards have the 32 pin CPU and have an 8mhz crystal.

On the '105 boards, I use the crystal as I value the accuracy over speed. For instance, the 8mhz crystal is good enough for a real clock.

```c
void board_init(char); /* initialize board */
void board_led(char); /* turn the LED on or off */
```
Call board_init(0) as the first in your main(). This will set up the internal oscillator ('103) or external crystal ('105) and the LED pin. All other pins remain as open inputs. The input value is ignored for now (use zero).

Call board_led() to turn the LED on or off. Zero turns it off, non-zero turns it on.

If other very cheap boards show up on eBay, I will buy them and add support through this library

Note that the conditionals expect -DSTM103 or -DSTM105 when compiling.