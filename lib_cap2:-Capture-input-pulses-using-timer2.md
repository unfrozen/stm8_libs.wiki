This library captures input pulses and gives you the duration. By choosing the prescaler, you can capture pulses from 4 milliseconds to 65 seconds.
```c
void cap2_init(char);

#define CAP2_16_MHZ     0       /* capture up to 4 ms */
#define CAP2_1_US       4       /* capture up to 65 ms */
#define CAP2_4_US       6       /* capture up to 1/4 sec */
#define CAP2_1_MS       14      /* capture up to 65 sec */

char cap2_count(void); /* Get count of captures waiting */
int cap2_get(void); /*  Get capture value (wait if needed) */
int cap2_overflow(void); /* Get overflow count */
```