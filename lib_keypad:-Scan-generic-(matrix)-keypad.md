This library scans a keypad and returns key values. You can choose any pins for the rows (inputs) and columns (outputs). If a pin is "true open drain", you need to put a pull-up resistor on it.
```c
void keypad_init(KP_PIN *, KP_PIN *); /* row config, column config */
void keypad_poll(void); /* Poll for keypad status, call every millisecond */
char keypad_getc(void); /* Get key from keypad. Key or zero (bit-7 set for key release) */
void keypad_kmap(char *); /* Install keypad map */
```
Here is the stm8s103 with a keypad I bought on ebay. It has the header already on the ribbon cable
and self-adhesive on the back (but not very sticky). I bought two for 78 cents each.
<br>
![Keypad front](http://www.hodges.org/rh/stm8/lib_keypad/keypad2_sm.jpeg)
<br>
Here is some sample code for the keypad shown above:
```c
#include "lib_keypad.h"

/* Rows are D3, D2, D1, C7 */

const KP_PIN cfg_rows[] = {
    { &PD_ODR, 0x08},
    { &PD_ODR, 0x04},
    { &PD_ODR, 0x02},
    { &PC_ODR, 0x80},
    { (void *) 0, 0}
};

/* Columns are C6, C5, C4, C3 */

const KP_PIN cfg_cols[] = {
    { &PC_ODR, 0x40},
    { &PC_ODR, 0x20},
    { &PC_ODR, 0x10},
    { &PC_ODR, 0x08},
    { (void *) 0, 0}
};
/*  Keymap is Digits plus * # A B C D */
static char key_map[] = "147*2580369#ABCD";

int main()
{
    /* setup */
    keypad_init(cfg_rows, cfg_cols);
    keypad_kmap(key_map);

    do {
	key = keypad_getc();
	if (!key)
	    continue;
	uart_puts("Got key :");
	uart_put(key & 0x7f);
	if (key & 0x80)
	    uart_puts(" (released)");
	uart_crlf();
    } while(1);
}
```
Configuration:
```c
#define KP_BUFSIZE      11      /* may be any arbitrary size */

#define KP_DEBOUNCE     40      /* debounce count in milliseconds */
#define KP_KEY_REL              /* notify when key is released (bit-7 set) */
#define KP_POLL_MS      4       /* actual key polling rate, milliseconds */
```
