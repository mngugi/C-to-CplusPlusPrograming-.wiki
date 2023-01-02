## Welcome to the C-programing-Recap wiki!
### HelloWorldFunc.c
**Code:**
```C
/****************************************************************
* Author : Mwangi Ngugi
* Purpose : a simple hello world using a function
*
*Function to me is the beging of coding , however learning basics
* is important
*****************************************************************/
#include<stdio.h>
void start()
{
	printf("Hello World C Coders");
}
int main()
{
   // calls the start function
   start();
   return 0;
}
```
This code defines a simple C program that prints "Hello World C Coders" to the console. The program consists of two functions: start and main.

The start function is defined with the void return type, which means it does not return a value when it is called. It simply prints the string "Hello World C Coders" to the console using the printf function.

The main function is the entry point of the program. It is defined with the int return type, which means it returns an integer value when it is called. In this case, the main function calls the start function and then returns 0 to indicate that the program ran successfully.

To compile and run this program, you would need to save the code to a file with a .c extension, such as "hello.c", and then use a C compiler to compile the code. For example, you could use the gcc compiler on the command line as follows:

**Code**
`gcc hello.c -o hello`
This would create an executable file called "hello" that you could run to execute the program. When you run the program, it will print "Hello World C Coders" to the console.

---

### Arithmetic.h
**Code:**
```C
/****************************************************************
* Author : Mwangi Ngugi
* Purpose : Creating  headers
* this is an arithmetic.h header
*
*****************************************************************/
void Subtract(int i, int j)
{
    printf("Subtraction Results = %d\n\n", i-j);
}

void Add(int i, int j)
{
    printf("Addition Results = %d\n\n", i+j);
}

void Multiplication(int i, int j)
{
    printf("Multiplication Results = %d\n\n", i * j);
}

void Division(int i, int j)
{
    printf("Division Results = %d\n\n", i/j);
}
void Modulus(int i, int j)
{
    printf("Division Results = %d\n\n", i%j);
}
```
This code defines a set of functions that perform various arithmetic operations, including addition, subtraction, multiplication, division, and modulus.

The functions are defined with the void return type, which means they do not return a value when they are called. Instead, they perform their computation and print the result using the printf function.

The int type is used for the parameters i and j, which means that these parameters are expected to be integers when the functions are called.

The printf function is used to print the result of the computation to the console. Each function has a different format string that specifies how the result should be printed. For example, the Add function uses the format string "Addition Results = %d\n\n", which means that the result should be printed as a decimal integer followed by a newline character.

This code could be used in a C program by including the header file and calling the functions with appropriate arguments. For example:

**Code**
```C
#include "arithmetic.h"

int main() {
  Add(10, 5);
  Subtract(10, 5);
  Multiplication(10, 5);
  Division(10, 5);
  Modulus(10, 5);
  return 0;
}
```
This would print the results of the arithmetic operations to the console.





