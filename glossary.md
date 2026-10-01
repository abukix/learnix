# Glossary

Computer science and programming terms in plain language, in alphabetical order. Each entry is one or two sentences with an example. Terms that need more get their own note.

## Bug

A mistake in a program that makes it behave differently from what was intended.

**Example:** a cleanup script that deletes files newer than 30 days instead of older.

## Bytecode

Instructions for a virtual machine rather than directly for the CPU.

**Example:** Python compiles `app.py` to bytecode and can cache imported modules as `.pyc` files in `__pycache__/`.

**Don't confuse with:** machine code, which the CPU runs directly.

## Code

Instructions written in a programming language. Also called source code.

**Example:** `print("hello")`

## Compiler

A program that translates code from one form to another, often into machine code, before it runs.

**Example:** `gcc` turns C source code into an executable.

**Don't confuse with:** interpreter, which executes the program itself.

## Console

A text interface where a program shows output and can read input. Often used interchangeably with "terminal".

**Example:** `print("hello")` run from a terminal shows `hello` there.

## Expression

Code that produces a value.

**Example:** `2 + 3` produces `5`.

**Don't confuse with:** statement, which performs an action.

## Interpreter

A program that executes code directly, without producing a separate executable first.

**Example:** `python3 app.py` starts the Python interpreter, which runs `app.py`.

**Don't confuse with:** compiler. CPython uses both: it compiles to bytecode, then interprets it.

## Logic error

A mistake where the program runs without crashing but gives the wrong result.

**Example:** `a + b / 2` as the average of `4` and `6` gives `7.0`, because division happens first. `(a + b) / 2` gives `5.0`.

## Machine code

Binary instructions that a CPU runs directly. They are specific to a CPU architecture.

**Example:** a program built only for x86-64 does not run natively on an ARM64 server.

## Program

A set of instructions that a computer can run to do a task.

**Example:** `ls` is a program that lists files.

**Don't confuse with:** process, which is a running instance of a program.

## Runtime

The period while a program is running. It can also mean the software a program needs in order to run.

**Example:** "it failed at runtime" uses the first meaning; "the Node.js runtime" uses the second.

## Runtime error

An error that happens while a program is running, even though its syntax is valid.

**Example:** `1 / 0` raises `ZeroDivisionError`.

## Statement

A complete instruction that performs an action.

**Example:** `x = 2 + 3` is a statement. The `2 + 3` inside it is an expression.

## Syntax

The rules for how code must be written in a language.

**Example:** Python requires a colon at the end of an `if` line.

## Syntax error

Code that breaks the language's rules. Python reports it before running any line of that file.

**Example:** `print("hello"` fails with `SyntaxError: '(' was never closed`.
