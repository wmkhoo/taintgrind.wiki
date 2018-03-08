A classical example would be (see also [misprint.c](https://github.com/wmkhoo/taintgrind/blob/master/tests/misprint.c)):

```
/* misprint.c */
#include <stdio.h>
#include <stdlib.h>

void hello_function()
{
    printf("INFO: Hello World!\n");
}

/* 
 * $ VAL=`readelf -s misprint | grep secret_function | awk '{print $2}'` && printf "%d\n" 0x$VAL
 */
void secret_function()
{
    printf("INFO: Oh no! The application is compromised!\n");
}

int main(int argc, char** argv)
{
    int i;
    int val;
    int iter;
    int buffer[10];
    int canary;
    void (*func)(void);

    if (argc != 3) { return(1); }

    iter = atoi(argv[1]);
    val = atoi(argv[2]);

    /* It should print Hello World! */
    func = &hello_function; 

    canary = UNINTIALIZED;

    /* If iter > 10 then a buffer overflow will occur */
    for (i = 0; i < iter; i++)
        buffer[i] = val;

    /* 
     * ... if the buffer overflow is "severe enough", 
     * it may overwrite the function pointer with user data, 
     * e.g. a pointer to the secret function
     */
    func();

    return(0);
}
```

Compile the application:

`$ cc   -g -O0 -fno-inline -fno-omit-frame-pointer -fno-stack-protector -m32 misprint.c -o misprint`

or run

`make check`

To compile taintgrind/tests/misprint.c

Run it with "safe" parameters, it simply prints Hello World.

```
$ ./misprint 1 1
INFO: Hello World!
```

If I run it with parameters that lead to a buffer overrun attack (you may have to find the pointer to the secret function):
 
```
$ VAL=`readelf -s misprint | grep secret_function | awk '{print $2}'` && printf "%d\n" 0x$VAL
134513809
$ ./misprint 12 134513809
INFO: Oh no! The application is compromised!
```

Running this test case with
`valgrind --tool=taintgrind -- taintgrind/tests/misprint 12 134513924`
gives this output
```
0x8048615: main (misprint.c:45) | STORE t18_10366 = t14_7982 | 0x8048504 | 0xffffffff | canary <- t14_7982
...
0x8048623: main (misprint.c:44) | t55_450 = LOAD I32 t53_1077 | 0x8048504 | 0xffffffff | t55_450 <- val
...
0x8048615: main (misprint.c:45) | STORE t59_291 = t55_450 | 0x8048504 | 0xffffffff | func <- t55_450
...
0x8048625: main (misprint.c:52) | t5_11953 = LOAD I32 t3_7605 | 0x8048504 | 0xffffffff | t5_11953 <- func
0x8048628: main (misprint.c:52) | JMP t5_11953 | 0x8048504 | 0xffffffff | t5_11953
```
The jump target at line 52 is tainted. Taint flows from value to func to the jump.

You can generate the taint graph by running:
```
valgrind --tool=taintgrind -- taintgrind/tests/misprint 12 134513924 2>&1 | python taintgrind/log2dot.py | tee misprint.dot
dot -Tpng misprint.dot -o misprint.png
```
The taint graph is equally hard to tell, but I tried to highlight the tainted jump in red.
![misprint](https://github.com/wmkhoo/taintgrind/raw/master/images/misprint.png)

Credit to Giuseppe Di Guglielmo for the test case