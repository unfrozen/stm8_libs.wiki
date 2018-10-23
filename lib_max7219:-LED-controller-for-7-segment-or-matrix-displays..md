The MAX7219 display driver can handle 64 LED segments or dots. It is easy to connect them together to form larger displays. There are many 8 digit 7-segment LED modules on eBay for less than two dollars each. And there are modules with 4 of the 8x8 displays (8 x 32 dots) for less than five dollars each. For testing, I connected three of the 7-segment modules together to form a chain. For the dot matrix displays, I connected two of the 4-chip modules together to make a 8x64 dot display. Either way, you only need to use three data pins, 5V, and ground for any number of units.

<table><tr><td>
<a href="https://www.ebay.com/itm/Hot-Red-MAX7219-8-Digit-for-Arduino-SPI-Control-LED-Display-Module-Digital-Tube-/263460001999">
<img src="http://www.hodges.org/rh/stm8/max7219_7seg.jpeg"><b><h2>8 digits, 7-segment</h2></a></td>
<td><a href="https://www.ebay.com/itm/1pcs-MAX7219-Dot-Matrix-Module-For-Arduino-Microcontroller-4-In-One-Display/183458085518">
<img src="http://www.hodges.org/rh/stm8/max7219_dots.jpeg"><br><h2>8 dots x 32</h2></a></td>
</tr></table>

This library starts with m7219_init() taking the type of display and the number of MAX7219 devices. The type can be 7-segments, dot matrix with a provided font, or purely graphic (you supply the dot data directly.) 

For 7-segment and dot matrix with font, you supply ASCII characters or strings and the library converts them into the correct segments or dots. You can set the overall brightness. For the dot matrix type, you can use a "marquee" mode to make your message move across the display. The 7-segment display can handle the ASCII digits (of course), space, hyphen, and the letters "ABCDEFHJLOPSU". 
```c
void m7219_init(char, char); /* in: type, device count */

#define MAX7219_7SEG    1       /* 8 7-segment LEDs */
#define MAX7219_DOT     2       /* 8x8 LED matrix(es), using 5x8 font */
#define MAX7219_GRAPH   3       /* 8x8 LED matrix(es), sending graphics */

/* Comment out or erase the definition for MAX7219_DOT if you don't use
 * the font bitmap. The font uses 480 bytes of program memory.
 * Both MAX7219_DOT and MAX7219_GRAPH use an extra 9 bytes of RAM.
 */

void m7219_putc(char); /* in: digit/char (ASCII)/graphic. If 7SEG, bit-7 is decimal point */
void m7219_puts(char *); /* in: string (Note: for graphics, zero is valid, so use m7219_putc() instead) */
void m7219_curs(char, char); /* Set cursor position. in: line or device# (0-max), column */
void m7219_clear(void); /* Clear all displays */
void m7219_bright(char); /* Set LED intensity. in: 0 (minimum) to 15 (maximum) */

void m7219_option(char); /* Set LED options */

#define MAX7219_WRAP    1       /* wrap around to first row & column */
#define MAX7219_NOWRAP  2       /* don't wrap, ignore extra data */
#define MAX7219_MARQUEE 3       /* begin marquee: don't show until wrap */
```
