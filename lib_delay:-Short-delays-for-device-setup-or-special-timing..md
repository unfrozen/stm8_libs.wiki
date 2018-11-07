This library comes out of my LCD library, where the LCD controller needed delays during setup and also between data bytes. It really should be shared as a separate library so the code is not copied everywhere. I have not yet removed the code from lib_lcd, but soon... (I will have to re-test a lot of modules.)
```c
void delay_500ns(void);         /* 500 microseconds */
void delay_usecs(char);         /* 1 to 255 microseconds */
void delay_50us(void);          /* 50 microseconds */
void delay_ms(unsigned char);   /* 1 to 255 milliseconds (setup code) */
```
These all waste CPU cycles. Using delay_ms() during a device setup is fine. But when everything is running, it would probably be better to use something based on a clock and interrupts. See my lib_clock library to see an easy way to get a callback every millisecond.