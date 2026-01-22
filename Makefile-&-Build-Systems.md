# Makefile & Build Systems

Covers Makefile fundamentals, cross-compilation, and mixed C/C++ builds.

## Topics
- Makefile Basics
- Variables & Rules
- Multi-file Projects
- C and C++ Integration
- Cross Compilation

----------------------------------------------------------------------------------
Source (.c / .cpp)
   ↓
Preprocessing
   ↓
Compilation
   ↓
Assembly
   ↓
Linking


1️⃣ Macro Expansion

What happens

Replaces macros with their actual values or code

Directives involved

#define

#undef

Examples

#define MAX 10
#define SQR(x) ((x)*(x))


After preprocessing:

int a = 10;
int b = ((5)*(5));


⚠️ No type checking
⚠️ Can cause side effects if not careful

2️⃣ Header File Inclusion

What happens

Replaces #include with the actual contents of the header file

Directives

#include <stdio.h> → system header

#include "myfile.h" → user header

Process

Textual copy-paste

Happens recursively

Header Guards

#ifndef MYFILE_H
#define MYFILE_H
// declarations
#endif


Prevents multiple inclusion

3️⃣ Conditional Compilation

What happens

Includes or excludes code based on conditions

Directives

#if

#ifdef

#ifndef

#elif

#else

#endif

Use cases

Platform-specific code

Debug builds

Feature toggles

#ifdef DEBUG
printf("Debug mode\n");
#endif

4️⃣ Macro Arguments & Replacement Rules

Function-like macros

#define ADD(a,b) ((a)+(b))


Token Pasting

#define JOIN(a,b) a##b


Stringizing

#define STR(x) #x

5️⃣ Predefined Macros

Common predefined macros

__FILE__

__LINE__

__DATE__

__TIME__

__func__

__STDC__

Used for:

Debugging

Logging

Diagnostics

6️⃣ Comment Removal

What happens

All comments are removed

// single line
/* multi line */


After preprocessing → gone

7️⃣ Line Control Directives

Directive

#line

Purpose

Changes line numbers and file names

Used by compilers & debuggers

#line 100 "generated.c"

8️⃣ Trigraphs & Digraphs (Advanced / Legacy)

Purpose

Represent characters not available on some keyboards

Example

??=   →   #


⚠️ Rarely used today
⚠️ Mostly historical

9️⃣ Include Search Path Resolution

Order

Current directory (for "file.h")

Include paths (-I)

System directories

Example:

gcc -I./include main.c

-----------------------------------------------------------------------------------


### 1️⃣ BUILD SYSTEM FUNDAMENTALS

**Build Basics**

* What is a build system

* Why build systems are needed

* Source files vs object files

* Compilation vs linking

* Build pipeline overview

   * Preprocessing

   * Compilation

   * Assembly

   * Linking

* Build automation concept

**Build Outputs**

* Executable files

* Object files (.o)

* Static libraries (.a)

* Shared libraries (.so)

### 2️⃣ GCC / G++ COMPILATION BASICS

**Compiler Basics**

* gcc vs g++

* Compiling single file

* Compiling multiple files

* Separate compilation

**Common Compiler Flags**

* -Wall

* -Wextra

* -Werror

* -g

* -O0, -O1, -O2, -O3

* -std=c11, -std=c++17

* -I (include path)

* -L (library path)

* -l (link library)

### 3️⃣ INTRODUCTION TO MAKE & MAKEFILE

**Make Basics**

* What is make

* What is a Makefile

* Why Makefile is used

* How make decides what to build

* Timestamp-based builds

**Makefile Structure**

* Target

* Dependency (prerequisite)

* Recipe (commands)

* Tabs vs spaces (critical rule)

### 4️⃣ SIMPLE MAKEFILE (BEGINNER)

**Basic Rules**

* Single target Makefile

* Multiple target Makefile

* Default target

**Example Concepts**

* Build executable from one .c / .cpp

* Build executable from multiple files

* Clean target

### 5️⃣ MAKEFILE VARIABLES

**Variable Basics**

* User-defined variables

* Using variables

**Automatic Variables**

* $@ → target

* $< → first dependency

* $^ → all dependencies

* $? → newer dependencies

**Variable Types**

* Recursive (=)

* Simple (:=)

* Conditional (?=)

* Append (+=)

### 6️⃣ RULE TYPES

**Rules**

* Explicit rules

* Implicit rules

* Pattern rules (%.o : %.c)

* Static pattern rules

**Special Targets**

* .PHONY

* .DEFAULT

* .PRECIOUS

* .INTERMEDIATE

### 7️⃣ HEADER FILE DEPENDENCY MANAGEMENT

**Header Handling**

* Header inclusion problem

* Rebuild issues

**Dependency Generation**

* -M

* -MM

* Auto-generated .d files

* Including dependency files in Makefile

### 8️⃣ MULTI-FILE & MODULAR PROJECTS

**Project Structure**

* src/

* inc/

* build/

* bin/

* lib/

**Build Concepts**

* Separate compilation

* Linking multiple object files

* Reusable Makefile structure

* Sub-Makefiles

### 9️⃣ STATIC & SHARED LIBRARIES

* Static Libraries

* Creating static libraries (ar)

* Indexing (ranlib)

* Linking static libraries

**Shared Libraries**

* Creating shared libraries (.so)

* Position Independent Code (-fPIC)

* Runtime linking

* Library versioning basics

### 🔟 DEBUG & RELEASE BUILDS

**Build Configurations**

* Debug build

* Release build

* Flags

* Debug symbols (-g)

* Optimization flags

* Conditional flags using variables

### 1️⃣1️⃣ ADVANCED MAKEFILE FEATURES

**Advanced Concepts**

* Conditional statements (ifeq, ifneq)

* Functions in Makefile

* Wildcards

* Shell commands inside Makefile

* Eval function

### 1️⃣2️⃣ CROSS COMPILATION (IMPORTANT FOR EMBEDDED)

**Cross Compilation Basics**

* What is cross compilation

* Toolchain concept

* Compiler prefix (arm-none-eabi-)

* Sysroot

* Target vs host

**Embedded Makefiles**

* Bare-metal builds

* Linker scripts (.ld)

* Memory maps

* Startup files

### 1️⃣3️⃣ COMMON BUILD ERRORS & DEBUGGING

**Common Errors**

* Undefined reference

* Multiple definition

* Missing symbols

* Header conflicts

**Debugging Builds**

* Verbose make (make V=1)

* Checking symbol tables

* nm / objdump basics

### 1️⃣4️⃣ INTRODUCTION TO CMAKE (MODERN BUILD SYSTEM)

**CMake Basics**

* What is CMake

* Why CMake over Makefile

* Out-of-source builds

* Build directory concept

**CMakeLists.txt Structure**

* cmake_minimum_required

* project

* add_executable

* add_library

* target_link_libraries

### 1️⃣5️⃣ MODERN CMAKE (ADVANCED)

**Target-Based Design**

* Targets vs global flags

* Interface / private / public

* C++ standard settings

**Large Projects**

* Subdirectories

* External dependencies

* Toolchain files

### 1️⃣6️⃣ REAL-WORLD BUILD PRACTICES

**Best Practices**

* Incremental builds

* Clean builds

* Modular Makefiles

* Version control integration

* CI/CD basics

### 1️⃣7️⃣ MAKEFILE VS CMAKE

**Comparison**

* When to use Makefile

* When to use CMake

* Embedded vs Desktop builds

* Performance trade-offs

### 1️⃣8️⃣ INTERVIEW & PRACTICAL KNOWLEDGE

**Must-Know Questions**

* How does make decide to rebuild?

* Difference between static and shared libraries

* What is cross compilation?

* What causes undefined reference errors?