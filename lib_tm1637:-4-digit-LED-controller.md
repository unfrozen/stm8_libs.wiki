This library gives you easy control of the TM1637 4-digit LED module. These are very cheap on eBay. I just bought five for 81 cents each. Like my other LED libraries, you get the decimal digits, many alphabetic characters, space, hyphen, and underscore.
```c
#include "lib_tm1637.h"
void tm1637_init(void); /* initialize controller */
void tm1637_putc(char); /* send digit or character to display */
void tm1637_puts(char *); /* send string to display */
void tm1637_curs(char); /* set cursor position */
void tm1637_blink(char); /* make display blink N * 1/100 second (10mS to 2.55 seconds), zero for normal. */
void tm1637_colon(char); /* turn colon on or off */
```
![digits and colon](http://www.hodges.org/rh/stm8/lib_graphic/2422.jpeg)
![text](http://www.hodges.org/rh/stm8/lib_graphic/cola.jpeg)

This module does not have decimal points, but a colon in the middle. If your string has a colon after the first two chars, the library will turn it on for you. If your string does not have a colon, it will turn off. You can also control with `tm1637_colon(val)`. For example, you might write the clock string "12:05" and clear the colon half a second later to get a blinking effect.

You can use the example/test program test_tm1637.c as a starting point to create your own project.
[Example code](https://github.com/unfrozen/stm8_tests)

IMPORTANT: Remove capacitor C4 from the back of the module. It interferes with the data signal. I measured 5.3k from Vcc to data and 9.6k from Vcc to clock, so you probably don't need pullups.