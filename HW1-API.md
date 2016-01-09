# HW1 API
Shell emulator

## Data structures 
```c
/* shell_structs.h */

typedef struct {
    int type;
    char *text;
} token;

typedef struct {
    int input;
    int output;
    int argc;
    char **argv;
} cmd;
```

## Parser
```c
/* parser.h */

/* Fills a buffer with user input (doesn't allocate) */
int buffer_input(char *buf);

/* 
 * Allocates and fills an array of tokens, and passes the
 * number by reference. 
 */
token **tokenize(char *buf, int *num_tokens);

/*
 * Allocates and fills an array of commands and passes the
 * number by reference.
 */
cmd **parse(token **tokens, int *num_commands);
```

## Execute shell
```c
/* execute_shell.h */
    
/* Prints the shell prompt. */ 
void print_prompt();
    
/* Executes and returns status of execution. */
int execute_commands(cmd **commands, int n);
```

## Testing
```c
/* unit_tests.c */

/* Print out tokens in array */ 
void print_tokens(token **tokens, int n);

/* Print out commands in array */ 
void print_commands(cmd **commands, int n);

/* Test tokenize function */
int test_tokenize(char *test_str);
```

