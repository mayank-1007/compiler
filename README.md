# Compiler (Mayank)

This repository contains a small C++ compiler project maintained by **Mayank**.

## Build

Run `make` in the project root to build the compiler executable:

- output binary: `comp`

## Basic Usage

1. Create an input program file (for example `myprogram.txt`).
2. Run `comp myprogram.txt`.
3. The compiler emits assembly output (`.asm`) for the input.

## Project Layout

- `src/` — compiler source code (frontend, backend, tokens, nodes)
- `Makefile` — build definition

## Note

This README was simplified to keep only essential project information.

\<assign> -> **let** **Identifier** **=** \<expr>

\<O> -> **<** | **>** | **:**

## Backend

The backend of our compiler is composed of three parts:

1. Static semantics
2. Code generation
3. and optimization

### Static Semantics

The only static semantics imposed by the compiler are proper use of variables. Before using a variable, you must first declare it using the **var** keyword.

In our language scopes are imposed by blocks denoted by **start** and **end**, conditionals denoted by **if**, and loops denoted by **iter**.

For our compiler, we implement **local scoping** in contrast to global scoping.

### Code Generation
We traverse the decorated parse tree for each node generate corresponding assembly code.

### Optimization
For optimization we remove redundant assembly code statements to read from stack memory when we just wrote to that same location in stack memory.

For example, consider the following program:

```
program
var id1
start
let id1 = 2 ,
print id1 ,
end
```

For which the compiler generates the following assembly code:

```
PUSH
PUSH
LOAD 2
STACKW 1
STACKR 1
STORE T0
WRITE T0
POP
POP
STOP
T0 0
```

The optimization removes the `STACKR 1` statement since it is immediately preceded by `STACKW 1`.
