The UART is pretty easy to use, but there are a lot of options and it might be easy to miss some detail. For instance, I spent an hour (it seemed) with my oscilloscope watching bits sent at the wrong baud rate. Turns out I did not notice a note in the manual that BRR2 must be written before BRR1. Problem solved. Moral of the story: It's better to put good code in a library and forget about it.

This library uses either UART1 or UART2, depending on whether you are compiling for the -103 or -105 CPU. It expects that the -103 uses the 16mhz internal oscillator and the -105 uses the 8mhz crystal.

The default RX and TX buffer sizes are 16 each, but you can change these in lib_uart.h For example, if your input is a command line interface, you might reduce the RX size to 4. If you output long lines and don't want to wait for the TX buffer to empty, you might increase the TX buffer to 64.
```c
#define UART_BUF_RX     16      /* must be power of 2 */
#define UART_BUF_TX     16      /* must be power of 2 */

void uart_init(unsigned short); /* in: baud rate (see defines in header) */
char uart_rsize(void); /* Get number of bytes waiting in RX buf */
char uart_get(void); /* Get next received byte (wait for it) */
void uart_put(char); /* Send byte */
void uart_puts(char *); /* Send string (ending with binary 00) */
void uart_crlf(void); /* Send CR/LF (0x0d 0x0a) */
/*
 *  Get hardware and buffer RX overruns
 */
short uart_over_hw(void);
short uart_over_buf(void);
```