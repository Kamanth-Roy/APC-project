# 🔢 Arbitrary Precision Calculator (APC) in C

## 📌 Project Overview

The **Arbitrary Precision Calculator (APC)** is a command-line calculator developed using C programming and Data Structures & Algorithms (DSA).

The main objective of this project is to perform arithmetic operations on very large positive and negative integers that exceed the storage limits of standard C data types such as `int` and `long long`.

Instead of storing the complete number in a single variable, APC represents each decimal digit as an individual node in a **Doubly Linked List (DLL)**.

This approach allows the calculator to process large integer operands dynamically, with practical limits determined by available system memory.

## 🎯 Project Objectives

- Overcome the fixed-width limitations of standard integer data types.
- Implement arithmetic operations using Doubly Linked Lists.
- Understand digit-by-digit arithmetic algorithms.
- Apply pointers and dynamic memory allocation.
- Implement signed integer arithmetic.
- Improve problem-solving and algorithmic thinking.

## ⚙️ Features

- **Arbitrary-Length Integers:** Supports large integer operands beyond standard integer limits.
- **Four Arithmetic Operations:** Addition, subtraction, multiplication and division.
- **Positive and Negative Numbers:** Handles signed integer operands.
- **Doubly Linked List:** Stores one decimal digit per node.
- **Dynamic Memory Allocation:** Allocates memory according to the number of digits.
- **Input Validation:** Validates command-line arguments, operands and operators.
- **Leading Zero Removal:** Removes unnecessary zeros from operands and results.
- **Division by Zero Check:** Prevents division by zero.
- **Memory Management:** Releases dynamically allocated linked-list nodes.

## 🧠 Data Structure Used

### Doubly Linked List (DLL)

Each digit of an integer is stored in an individual node.

For example, the number `12345` is represented as:

```text
HEAD
  |
  v
[1] <-> [2] <-> [3] <-> [4] <-> [5]
                                      |
                                     TAIL
```

Each node contains three fields:

```c
typedef struct node
{
    struct node *prev;
    int data;
    struct node *next;
} node;
```

- `prev`: Points to the previous node.
- `data`: Stores an individual digit.
- `next`: Points to the next node.

The sign of an operand is maintained separately from its digit list.

## 🔄 How APC Works

The calculator follows these execution steps:

1. **Read Input:** Accepts two operands and one arithmetic operator through command-line arguments.
2. **Validate Input:** Checks the number of arguments, integer operands and supported operators.
3. **Determine Signs:** Identifies whether the operands are positive or negative.
4. **Create Linked Lists:** Converts each operand into a doubly linked list, storing one digit per node.
5. **Normalize Numbers:** Removes unnecessary leading zeros.
6. **Perform Arithmetic:** Calls the corresponding arithmetic function.
7. **Display Result:** Prints the calculated result.
8. **Free Memory:** Releases the allocated linked-list nodes.

## ➕ Arithmetic Operations

### 1. Addition (+)

- Performs digit-by-digit addition from right to left.
- Uses carry propagation when the sum exceeds 9.
- Handles operands with different numbers of digits.

**Example:**

```text
  128
+  47
-----
  175
```

### 2. Subtraction (-)

- Compares operand magnitudes before subtraction.
- Performs digit-by-digit subtraction from right to left.
- Uses borrowing when the minuend digit is smaller.
- Handles positive and negative results through sign management.

**Example:**

```text
  128
-  47
-----
   81
```

### 3. Multiplication (x)

- Uses digit-by-digit multiplication.
- Generates partial products.
- Adds shifted partial products to calculate the final result.
- Uses carry propagation.

**Example:**

```text
   12
x  13
-----
   36
+ 120
-----
  156
```

### 4. Division (/)

- Implements long division using repeated subtraction.
- Processes the dividend digit by digit.
- Builds the quotient by counting subtraction operations.
- Maintains the running remainder.
- Checks for division by zero.

**Example:**

```text
156 / 12 = 13
```

**Note:** Division currently produces an integer quotient without decimal or floating-point output.

## 🏗️ Project File Structure

```text
APC/
│
├── main.c      # Main function and operation selection
├── apc.h       # Header file, structures and function declarations
├── apc.c       # Linked-list operations and common utility functions
├── add.c       # Addition implementation
├── sub.c       # Subtraction implementation
├── mul.c       # Multiplication implementation
├── div.c       # Division implementation
│
└── README.md   # Project documentation
```

## 🛠️ Technologies & Concepts Used

| Technology / Concept | Application |
|---|---|
| C Programming | Core implementation |
| Doubly Linked Lists | Digit representation |
| Pointers | Node traversal and manipulation |
| Dynamic Memory Allocation | Runtime node creation |
| Command-Line Arguments | Input handling |
| Modular Programming | Separate arithmetic modules |
| Data Structures & Algorithms | Arithmetic implementation |

## 💻 Compilation and Execution

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd APC
```

### Step 3: Compile the Source Files

Using GCC:

```bash
gcc main.c apc.c add.c sub.c mul.c div.c -o apc
```

### Step 4: Execute the Program

**Addition:**

```bash
./apc 128 + 47
```

**Subtraction:**

```bash
./apc 128 - 47
```

**Multiplication:**

```bash
./apc 12 x 13
```

**Division:**

```bash
./apc 156 / 12
```

**Negative Operand:**

```bash
./apc -25 + 10
```

## 📥 Input Format

The calculator accepts exactly three command-line arguments:

```bash
./apc <operand1> <operator> <operand2>
```

| Argument | Description |
|---|---|
| Operand 1 | First integer |
| Operator | Arithmetic operator |
| Operand 2 | Second integer |

**Supported Operators:**

- `+` – Addition
- `-` – Subtraction
- `x` or `X` – Multiplication
- `/` – Division

Operands can be positive or negative integers.

## 🚀 Learning Outcomes

Through this project, I gained practical experience in:

- Implementing Doubly Linked Lists from scratch.
- Understanding pointer manipulation and node traversal.
- Performing arithmetic operations without relying on built-in integer arithmetic for complete operands.
- Managing dynamic memory allocation and deallocation.
- Implementing carry and borrow mechanisms.
- Understanding modular programming in C.
- Developing problem-solving skills through DSA concepts.

## 🔮 Future Enhancements

- Support for decimal and floating-point arithmetic.
- Improve division efficiency using optimized division algorithms.
- Add support for additional mathematical operations.
- Develop a graphical user interface.
- Improve error handling and memory-allocation failure management.

## 👨‍💻 Author
B Kamanth Roy
**Project:** Arbitrary Precision Calculator (APC)  
**Programming Language:** C  
**Domain:** Data Structures & Algorithms

---

⭐ **If you find this project useful, feel free to explore the source code and share your feedback!**

**Beyond built-in integer limits — one digit, one node, one operation at a time.**
