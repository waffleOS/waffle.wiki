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
    char *input;  /* NULL if stdin. */
    char *output; /* NULL if stdout. */
    char *error; /* NULL if stderr. */ 
    int argc;
    char **argv; /* NULL if no arguments. */
} cmd;
```

## Parser
```c
/* parser.h */

/* 
 * Fills a buffer with user input (doesn't allocate)
 * and returns the status. 
 */
int buffer_input(char *buf);

/* 
 * Takes in an ASCII null terminated character array, and 
 * allocates/fills an array of tokens, and passes the
 * number by reference.  
 */
token **tokenize(char *buf, int *num_tokens);

/*
 * Takes in an array of token pointers and the size of the
 * array and allocates/fills an array of commands and passes 
 * the number by reference.
 */
cmd **parse(token **tokens, int num_tokens, int *num_commands);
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

/* Print out tokens in array. */ 
void print_tokens(token **tokens, int n);

/* Print out commands in array. */ 
void print_commands(cmd **commands, int n);

/* Test tokenize function and returns status of test. */
int test_tokenize(char *test_str);

/* 
 * Unit test parse function
 * Tests the parse function given a specified
 * array of tokens and returns the status of the test.
 */
int unit_test_parse(token **tokens); 

/* Integration test of tokenize and parse. */
int int_test_parse(char *test_str) {
    /* Sample implementation */
    int token_status = test_tokenize(test_str);
    if (token_status == TOKEN_GOOD) {
        /* TODO: set up tokens using tokenize and a buffer. */
        int cmd_status = unit_test_parse(tokens);
    }
}
```

