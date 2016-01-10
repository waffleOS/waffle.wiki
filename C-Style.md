# C Style Guidelines 
Put any style rules here for consistency in our CS 124 implementation.

## Commenting
```c
/**
 * my_file.c
 * Contains functions and structs to foo a bar.
 */

/**
 * int my_func(int foo, bar *baz)
 * Takes a foo and makes a bar. (One line)
 *
 * @param foo The thing to use.
 * @param bar The thing to produce.
 * @return Status value.
 *
 * Detailed description.
 */

/* One-line comment. */

/**
 * Multi-line comment.
 */
```

## Pointers and memory allocation
```c
int *array; /* Asterisk with variable name. */
```

## Indentation
```c
int function() {
    int i;
    for (i = 0; i < N; i++) {
        foo();
    }

    if () { 
    }
    else {
    }
}
```

## Structs
```c
typedef struct {
    int field;
} new_struct;
```
