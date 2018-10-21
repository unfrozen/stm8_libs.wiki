This library gives a command line interface to your project. It receives keys from your input device and handles backspace. This is more involved than most, so I will describe the functions and follow up with sample code.

This code does its job, but I am not quite ready to call it "complete". I think it would be nice to have command auto-completion, for example. The help system could be better. But this is going into a tiny memory device. So I am not adding new features right now.
```c
void cli_init(COMMAND_CTX *);
char cli_poll(void); /* Poll UART for command characters.  out: non-zero = line is ready */
char cli_keynum(char *); /* Get command number. out: command number or zero (invalid) */
void cli_reset(void); /* Reset command line, to accept the next line. */

/*  Remove comment from string (comment char inside double quotes ignored)
 *  in:  string, 4 character string with comment chars (eg, "#;;;") */

void cli_comment(char *, char *); 

/*  Trim whitespace from buffer
 *  Spaces inside double quotes are left intact.
 *  out: final string length */

char cli_trim(char *);
*
 *  Tokenize string
 *
 *  Extra whitespace must be trimmed first. Suggest cli_trim() above.
 *  Tokens are separated by spaces or double quotes.
 *  Any string inside double quotes is a single token and the quotes are removed.
 *  An empty string returns a token count of zero.
 *  Any excess tokens above max # are not processed and show in the last token.
 *
 *  in: string, token pointers, max token count
 * out: token count
 */

char cli_tokenize(char *, char **, char);

void cli_help(void); /* Print available commands */
```
To keep the main program file from getting too busy, I put the CLI
info in a separate file. Here is what the file might look like:
```c
#define CMD_DATE        1
#define CMD_HELP        2
#define CMD_LIST        3
#define CMD_LOG         4
#define CMD_RESET       5
#define CMD_SET         6
#define CMD_SHOW        7
#define CMD_STATUS      8
#define CMD_TIME        9
#define CMD_TRIM        10
#define CMD_TEST        11

#define CMD_BUF         40
static char      cmdbuf[CMD_BUF];

COMMAND_TAB keyword_tab[] = {
    { CMD_HELP,   "?",      "Show commands" },
    { CMD_DATE,   "date",   "Set current date" },
    { CMD_HELP,   "help",   "Show commands" },
    { CMD_LIST,   "list",   "" },
    { CMD_LOG,    "log",    "Show activity log" },
    { CMD_RESET,  "reset",  "Reset log and counters" },
    { CMD_SET,    "set",    "Set option" },
    { CMD_STATUS, "status", "Get current status" },
    { CMD_TIME,   "time",   "Set current time" },
    { CMD_TRIM,   "trim",   "Set coarse and fine clock trim" },
    { CMD_TEST,   "test",   "Diagnostic function" },
    { 0, 0, 0}
};
```
And here is some example main code:
```c
    /* initialize CLI */
    ctx.tab     = keyword_tab;
    ctx.buf_in  = cmdbuf;
    ctx.buf_len = CMD_BUF;
    ctx.getc    = &uart_get;
    ctx.putc    = &uart_put;
    ctx.size    = &uart_rsize;
    cli_init(&ctx);

    /* main loop */
    do {
	if (cli_poll())
	    command_do();	/* handle UART command */
        /* rest of main loop */
    }

void command_do(void)
{
    char	*tokens[10], tokcount;
    char	k, c;
    short	limit;

    cli_trim(cmdbuf);
    cli_comment(cmdbuf, ";###");
    tokcount = cli_tokenize(cmdbuf, tokens, 10);
    if (!tokcount) {
	cli_reset();
	uart_crlf();
	uart_puts(cmdstr_command);
	return;
    }
    if (tokcount < 2)
	tokens[1] = "";
    uart_crlf();

    k = cli_keynum(tokens[0]);
    switch (k) {
    case CMD_DATE :
	do_cmd_date();
        break;
    case CMD_HELP :
	command_help(tokens[1]);
	break;
    case CMD_LIST :
    /* code for rest of commands */
    default :
	uart_puts(tokens[0]);
	uart_puts(": unknown command. Try 'help'.");
    }
    uart_crlf();

    cli_reset();
    uart_puts("Command >>");
}
```