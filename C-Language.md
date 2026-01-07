# C Language (Embedded)

### 1️⃣ C FUNDAMENTALS
**Program Structure**
* Structure of a C program
* main() function
* Header files (.h)
* Source files (.c)
* Compilation process (preprocess → compile → assemble → link)

**Tokens**
* Keywords
* Identifiers
* Constants
* Literals
* Operators
* Separators

### 2️⃣ DATA TYPES & VARIABLES
**Basic Data Types**
* char
* short, int, long, long long
* float, double, long double
* signed vs unsigned
* void

**Derived & User-Defined Types**
* array
* struct
* union
* enum
* typedef

**Variables**
* Declaration vs Definition
* Initialization
* Scope (block, function, file)
* Lifetime

### 3️⃣ STORAGE CLASSES
* auto
* register
* static
* static local
* static global
* extern

👉 Memory impact in stack / heap / data / bss

### 4️⃣ OPERATORS
**Arithmetic**
* '+' '-' '*' '/' '%'

**Relational & Logical**
* < > <= >= == !=
* && || !

**Bitwise**
* & | ^ ~
* << >>
* Bit masking
* Bit setting / clearing / toggling

**Other Operators**
* Assignment (=, +=, etc.)
* Increment / Decrement
* Conditional (?:)
* sizeof
* Comma operator
* Cast operator

### 5️⃣ CONTROL STRUCTURES
**Decision Making**
* if
* if-else
* else-if
* switch
* Loops
* for
* while
* do-while
* Nested loops
* Infinite loops
* Loop Control
* break
* continue
* goto (when & why to avoid)

### 6️⃣ FUNCTIONS
* Function declaration vs definition
* Function call flow
* Return values
* Passing arguments
* Call by value
* Call by reference
* Inline functions
* Static functions
* Recursion
* Stack behavior
* Base condition
* Tail recursion

### 7️⃣ POINTERS
**Basics**
* Pointer declaration
* Address & dereference
* NULL pointer
* Void pointer

**Advanced Pointer Concepts**
* Pointer to pointer (double pointer)
* Triple pointer
* Pointer arithmetic
* Pointers and arrays
* Array of pointers
* Pointer to array

**Function Pointers**
* Function pointer syntax
* Callback functions
* Use cases (drivers, state machines)

### 8️⃣ ARRAYS (ALL DIMENSIONS)
* 1D array
* 2D array
* 3D array
* Multi-dimensional memory layout
* Passing arrays to functions
* Array vs pointer difference

### 9️⃣ STRUCT, UNION, ENUM
**struct**
* Structure declaration
* Structure initialization
* Structure padding & alignment
* Structure pointers
* Nested structures
* Passing struct to functions

**union**
* Memory sharing concept
* Use cases (protocols, registers)

**enum**
* Enum values
* Enum vs macros
* Enum size

### 🔟 MEMORY MANAGEMENT
**Memory Segments**
* Stack
* Heap
* Data
* BSS
* Text

**Dynamic Memory Allocation (DMA)**
* malloc
* calloc
* realloc
* free
* Memory leaks
* Dangling pointers

⚠️ Difference between DMA vs static memory (important for embedded)

### 1️⃣1️⃣ PREPROCESSOR DIRECTIVES
* #include
* #define
* Macros with arguments
* #undef
* Conditional compilation
* #if
* #ifdef
* #ifndef
* #elif
* #pragma
* Header guards

### 1️⃣2️⃣ FILE HANDLING
* File pointers (FILE *)
* File modes
* fopen, fclose
* fprintf, fscanf
* fgets, fputs
* fread, fwrite
* fseek, ftell, rewind
* Binary vs text files

### 1️⃣3️⃣ COMMAND LINE ARGUMENTS
* argc
* argv
* Use cases
* Argument parsing basics

### 1️⃣4️⃣ ERROR HANDLING
* Return codes
* errno
* perror
* Defensive programming

### 1️⃣5️⃣ STANDARD LIBRARY
**Common Headers**
* stdio.h
* stdlib.h
* string.h
* stdint.h
* stdbool.h
* ctype.h
* math.h
* time.h

**String Functions**
* strlen
* strcpy, strncpy
* strcmp
* strcat
* memcpy
* memset
* memcmp

### 1️⃣6️⃣ TYPE QUALIFIERS
* const
* volatile (embedded critical)
* restrict

### 1️⃣7️⃣ BIT FIELDS (EMBEDDED)
* Bit fields in structs
* Register mapping
* Hardware register access

### 1️⃣8️⃣ LINKER & BUILD CONCEPTS
* Compilation vs Linking
* Static vs Dynamic linking
* Object files
* Symbol table
* Header vs source separation

### 1️⃣9️⃣ OPTIMIZATION & GOOD PRACTICES
* Code readability
* Modular design
* Naming conventions
* Avoiding macros misuse
* Stack vs heap decision
* MISRA C basics

### 2️⃣0️⃣ COMMON C PITFALLS
* Buffer overflow
* Uninitialized variables
* Pointer misuse
* Memory leaks
* Undefined behavior
* Signed/unsigned bugs

### 2️⃣1️⃣ ADVANCED / REAL-WORLD C (OPTIONAL BUT POWERFUL)

* State machines
* Circular buffers
* Ring buffers
* Lookup tables
* Finite State Machine (FSM)
* Protocol parsing
* Endianness
* Packed structures