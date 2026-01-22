### 1️⃣ C++ FUNDAMENTALS

**Program Structure**

* Structure of a C++ program

* main() function

* Header files (.h, .hpp)

* Source files (.cpp)

* Compilation process (preprocess → compile → assemble → link)

* Namespaces

* std namespace

* using keyword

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

* bool

* wchar_t, char16_t, char32_t

* signed vs unsigned

* void

**Derived & User-Defined Types**

* array

* struct

* union

* enum

* enum class

* typedef

* using

**Variables**

* Declaration vs Definition

* Initialization

* Scope (block, function, class, namespace)

* Lifetime

* auto

* decltype

### 3️⃣ STORAGE CLASSES & SPECIFIERS

**Storage / Specifiers**

* auto

* register (deprecated)

* static

* static data members

* extern

* mutable

* inline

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

* Bit set / clear / toggle

**Other Operators**

* Assignment (=, +=, etc.)

* Increment / Decrement

* Conditional (?:)

* sizeof

* typeid

* Scope resolution ::

**Cast Operators**

* static_cast

* dynamic_cast

* reinterpret_cast

* const_cast

### 5️⃣ CONTROL STRUCTURES

**Decision Making**

* if

* if-else

* else-if

* switch

**Loops**

* for

* while

* do-while

* Range-based for

* Nested loops

* Infinite loops

**Loop Control**

* break

* continue

* goto (when & why to avoid)

### 6️⃣ FUNCTIONS

**Function Basics**

* Declaration vs Definition

* Function call flow

* Return values

**Argument Passing**

* Call by value

* Call by reference

* const arguments

**Advanced Functions**

* Default arguments

* Function overloading

* Inline functions

* constexpr functions

* Static functions

**Recursion**

* Stack behavior

* Base condition

* Tail recursion

### 7️⃣ POINTERS & REFERENCES

**Pointers**

* Pointer declaration

* Address & dereference

* nullptr

* Void pointer

* Pointer to pointer

* Triple pointer

* Pointer arithmetic

* Pointer vs array

**References**

* Reference basics

* Reference vs pointer

* const reference

* Reference lifetime

### 8️⃣ ARRAYS (ALL DIMENSIONS)

**Arrays**

* 1D array

* 2D array

* 3D array

* Multi-dimensional memory layout

* Passing arrays to functions

* std::array

* Array vs pointer difference

### 9️⃣ OBJECT-ORIENTED PROGRAMMING

**Classes & Objects**

* Class definition

* Object creation

* Access specifiers (public, private, protected)

* this pointer

**Constructors & Destructors**

* Default constructor

* Parameterized constructor

* Copy constructor

* Move constructor

* Destructor

### 🔟 INHERITANCE & POLYMORPHISM

**Inheritance**

* Single inheritance

* Multiple inheritance

* Multilevel inheritance

* Hierarchical inheritance

* Virtual base classes

**Polymorphism**

* Function overriding

* Virtual functions

* Virtual destructor

* override keyword

* final keyword

* Base class pointers

### 1️⃣1️⃣ MEMORY MANAGEMENT

**Memory Concepts**

* Stack vs Heap

* Object lifetime

* RAII principle

**Dynamic Allocation**

* new

* delete

* new[]

* delete[]

**Smart Pointers**

* unique_ptr

* shared_ptr

* weak_ptr

### 1️⃣2️⃣ TEMPLATES

**Templates**

* Function templates

* Class templates

Template specialization

* Variadic templates

* typename vs class

### 1️⃣3️⃣ STL (STANDARD TEMPLATE LIBRARY)

**Containers**

* vector

* list

* forward_list

* deque

* set / multiset

* map / multimap

* unordered_set

* unordered_map

* stack

* queue

* priority_queue

**Iterators**

* Input

* Output

* Forward

* Bidirectional

* Random access

**Algorithms**

* sort

* find

* count

* binary_search

* lower_bound

* upper_bound

* for_each

### 1️⃣4️⃣ STRINGS & STREAMS

**Strings**

* std::string

* String operations

* stringstream

**Streams**

* iostream

* fstream

* cin / cout

* cerr / clog

### 1️⃣5️⃣ EXCEPTION HANDLING

**Exceptions**

* try

* catch

* throw

* Multiple catch

* Custom exceptions

* noexcept

### 1️⃣6️⃣ TYPE QUALIFIERS & KEYWORDS

**Type & Function Modifiers**

* const

* volatile

* mutable

* constexpr

* explicit

* delete keyword

* default keyword

### 1️⃣7️⃣ MOVE SEMANTICS

**Move Semantics**

* Lvalue vs Rvalue

* Move constructor

* Move assignment

* std::move

* Rule of 3

* Rule of 5

* Rule of 0

### 1️⃣8️⃣ LAMBDA EXPRESSIONS

**Lambdas**

* Lambda syntax

* Capture list

* Value vs reference capture

* Mutable lambdas

* Use cases

### 1️⃣9️⃣ MULTITHREADING & CONCURRENCY

**Concurrency**

* std::thread

* mutex

* lock_guard

* unique_lock

* condition_variable

* atomic

* Thread safety

### 2️⃣0️⃣ FILE HANDLING

**Files**

* File streams

* Text files

* Binary files

* File positioning

### 2️⃣1️⃣ BUILD & LINKING CONCEPTS

**Build System**

* Compilation vs Linking

* Static vs Dynamic libraries

* Object files

* Name mangling

* Makefile basics

* CMake basics

### 2️⃣2️⃣ OPTIMIZATION & BEST PRACTICES

**Good Practices**

* Const correctness

* Avoid raw pointers

* RAII usage

* Inline vs macros

* Cache-friendly design

* Readable code

### 2️⃣3️⃣ COMMON C++ PITFALLS

**Pitfalls**

* Memory leaks

* Dangling references

* Object slicing

* Shallow vs deep copy

* Multiple inheritance issues

* Undefined behavior

### 2️⃣4️⃣ ADVANCED / REAL-WORLD C++

**Advanced Topics**

* Design patterns

* State machines

* Custom allocators

* Embedded C++ (no STL / RTTI / exceptions)

* HAL design

* Performance-critical C++