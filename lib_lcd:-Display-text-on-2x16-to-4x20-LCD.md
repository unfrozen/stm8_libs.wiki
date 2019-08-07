This library is written for LCDs with the Hitachi HD44780 (or equivalent). That should include most of the cheap ones on eBay from 2x16 to 4x20. Note that since the library does not know the size of your LCD, you may need to clear the display yourself.
```c
void lcd_init(void);
void lcd_curs(char, char); /* Set LCD cursor position. in: line (0-3), column (0-19) */
void lcd_putc(char); /* Write character to LCD */
void lcd_puts(char *); /* Write string to LCD (zero terminated) */
void lcd_clear(void); /* Clear the display */
void lcd_mode(void); /* Set the display on/off and cursor modes */
```
To save output pins, I use the 4-bit data mode and just assume that 500 microseconds is enough for a data write operation. The STM8S103 has pins C4 to C7 conveniently available, so I chose those for the data lines. I hate convoluting data lines. C3 is the RS (command vs. data) and is very easy to set or clear when writing a command or data. If you are using the stm8s105, note that pins C1 and C2 are over-written. I suggest that you use those pins as inputs. The compiler output will warn you about this.

On the LCD, pin 5 is R/*W. To save a pin, wire this low. Pin 3 is contrast. Connect a potentiometer to 5 volts and ground to get an adjustable voltage. Most LCDs now have a backlight. Here are my experimental findings. I finally settled on 20 ohms and 16 mA for a good brightness.
```
20 ohms         15.9 mA         Very bright
40 ohms         14.1 ma
60 ohms         12.5 ma
220 ohms         6.6 ma         still bright enough, easy to read
```

ERRATA: I found that the timing in ```delay_usecs()``` was too short (needs a ```nop``` to get 4 cycles). I have fixed this in ```lib_delay.c``` and have removed the delay functions from lib_lcd.c