This library is written for LCDs with the Hitachi HD44780 (or equivalent). That should include most of the cheap ones on eBay from 2x16 to 4x20. Note that since the library does not know the size of your LCD, you may need to clear the display yourself.
```c
void lcd_init(void);
void lcd_curs(char, char); /* Set LCD cursor position. in: line (0-3), column (0-19) */
void lcd_putc(char); /* Write character to LCD */
void lcd_puts(char *); /* Write string to LCD (zero terminated) */
```
To save output pins, I use the 4-bit data mode and just assume that 500 microseconds is enough for a data write operation. The STM8S103 has pins C4 to C7 conveniently available, so I chose those for the data lines. I hate convoluting data lines. C3 is the RS (command vs. data) and is very easy to set or clear when writing a command or data.

On the LCD, pin 5 is R/*W. To save a pin, wire this low. Pin 3 is contrast. Connect a potentiometer to 5 volts and ground to get an adjustable voltage. Most LCDs now have a backlight. Here are my experimental findings. I finally settled on 20 ohms and 55 mA as a good brightness.
```
Ohms    LED V   Res V   mA      Perception
100.0   3.67    1.40    13.8    Not very bright
47.0    3.75    1.33    27.0    Soft glow, very readable
30.0    3.80    1.27    39.8    Soft glow, very readable
20.0    3.86    1.22    55.1    Soft glow, very readable
10.0    3.98    1.10    92.6    Brighter
6.7     4.05    1.02    119.4   Brightest
```
