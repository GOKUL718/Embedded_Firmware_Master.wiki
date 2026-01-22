# Makefile & Build Systems

Covers Makefile fundamentals, cross-compilation, and mixed C/C++ builds.

## Topics
- Makefile Basics
- Variables & Rules
- Multi-file Projects
- C and C++ Integration
- Cross Compilation

Source (.c / .cpp)
   ↓
Preprocessing
   ↓
Compilation
   ↓
Assembly
   ↓
Linking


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