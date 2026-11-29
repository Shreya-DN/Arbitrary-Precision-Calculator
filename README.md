
# Arbitrary Precision Calculator (APC)

## Project Overview

The Arbitrary Precision Calculator (APC) is a C-based calculator developed using Doubly Linked Lists to perform arithmetic operations on large numbers that exceed the range of standard C data types.

Each digit of an operand is stored in a separate node, allowing the calculator to handle large numbers efficiently without depending on fixed-size integer data types.

## Technologies Used

- Programming Language: C
- Data Structure: Doubly Linked List
- Concepts: Pointers, Dynamic Memory Allocation, Structures and Modular Programming

## Features

- Addition (+)
- Subtraction (-)
- Multiplication (x)
- Division (/)
- Modulus (%)
- Factorial (!)
- Supports positive and negative numbers
- Supports decimal numbers
- Handles large numbers beyond standard integer limits

## Project Structure

- `main.c` - Main function and program execution
- `apc.h` - Structure definitions, macros and function declarations
- `apc.c` - Linked list operations and utility functions
- `add.c` - Addition operation
- `sub.c` - Subtraction operation
- `mul.c` - Multiplication and factorial operations
- `div.c` - Division and modulus operations

## Compilation

Compile the project using GCC:

```bash
gcc main.c apc.c add.c sub.c mul.c div.c -o apc
```

## Execution

Run the program using:

```bash
./apc 123 + 456
```

## Sample Inputs and Outputs

**Example 1: Addition**

Input:
```bash
./apc 123 + 456
```

Output:
```text
579
```

**Example 2: Division**

Input:
```bash
./apc 10 / 3
```

Output:
```text
3.3333
```

## Learning Outcomes

Through this project, I gained practical experience in Doubly Linked Lists, dynamic memory allocation, pointer manipulation, modular programming and implementing arithmetic algorithms in C.

## Author

Shreya D N

GitHub: [Shreya-DN](https://github.com/Shreya-DN)
