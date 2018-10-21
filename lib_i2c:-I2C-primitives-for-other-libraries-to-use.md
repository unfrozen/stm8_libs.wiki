While working with different I2C devices, I seemed to be duplicating a lot of low level I2C code. Start, stop, ack, nack, etc. So why not put the lowest level code in its own library?
```c
void i2c_init(void);

void i2c_start(void);
void i2c_stop(void);

char i2c_rxbit8(void); /* receive 8 bits */
void i2c_txbit8(char); /* transmit 8 bits */
char i2c_getack(void);
void i2c_sendack(void);
void i2c_sendnak(void);

void i2c_clock0(void);
void i2c_clock1(void);
void i2c_data0(void);
void i2c_data1(void);
```
Note: I put the clock and data pins in lib_i2c.c and now I think they should be in lib_i2c.h (so the C source does not change if the pins move.) I may fix that some day.