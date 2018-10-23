If you are not familiar with a rotary encoder, it is a rotary switch with two active pins. When you rotate it, the pins change voltage and your software can keep track of how many clicks it has been rotated. Like many (or most?) encoders, this one just starts wherever it was left from last time. If you need a rotary switch that gives its absolute location, look for one that has BCD or Gray code outputs.

I have used rotary encoders with pins set to Interrupt-On-Change, but I was not happy with so many useless interrupts triggered by switch bounce. Polling every 1 to 4 milliseconds seems to work just fine.

[Here](http://www.goldmine-elec-products.com/prodinfo.asp?number=G20056) is one place selling the Alps rotary encoder. 
```c
/*  Setup
 *  in: number of steps, LIMITS or ROLLOVER
 */
void alps_init(char steps, char option);

#define ALPS_LIMITS   1         /* value stops at zero, maximum steps */
#define ALPS_ROLLOVER 2         /* below zero and over maximum rolls over */

/*
 *  Get current position (relative from setup)
 */
char alps_value(void);

/*
 *  Poll switch (recommended: 1 to 4 milliseconds
 */
void alps_poll(void);
```
