This library keeps a running system log. You can choose program memory (Flash) or EEPROM
and the number of log entries to store. Each entry uses 4 bytes. Use log_scan() with your
callback function to read the log entries. Each log entry has a numeric type, and the
day, minute, and second.
```c
void log_init(char *, short); /* in: base address, number of entries */
void log_second(void); /* Advance log timestamp (call every second) */
void log_erase(void); /* Erase all log entries */
char log_write(char); /* Write new log entry. in: event type */
void log_scan(void (*callback)(LOG_ENTRY *)); /* Scan all log entries. in: callback function for each entry */
short log_valid(void); /* Get count of valid log entries */
```
Here is some example code:
```c
#define LOG_BASE	EEPROM
#define LOG_COUNT	100

#define LOG_STARTUP	1

#include "lib_log.h"

void print_log(LOG_ENTRY *);

main()
{
    /* ... */
    log_init(&LOG_BASE, LOG_COUNT);
    /* ... */
    log_write(LOG_STARTUP);
    /* ... */
    log_scan(print_log);
    /* ... */
}

void print_log(LOG_ENTRY *log)
{
    /* do something with LOG_ENTRY *log */
}
```