# Python

I come from an SRE background and I'm learning Python from the fundamentals up, to automate operations work and build tools. Each concept below gets its own note, written from [`_TEMPLATE.md`](../../_TEMPLATE.md). Short definitions live in the [glossary](../../glossary.md).

## What Python is

> Python is an interpreted, interactive, object-oriented programming language. It incorporates modules, exceptions, dynamic typing, very high level dynamic data types, and classes.
>
> Source: [Python documentation, General FAQ](https://docs.python.org/3/faq/general.html#what-is-python)

**In short:** I write readable instructions, and Python runs them for me, with no separate build step.

In DevOps, Python fits the space between a shell script that has grown too big and a full application: automation, API calls, log parsing, and internal tools.

- **Readable:** indentation defines code blocks, so the layout of the code shows its structure.
- **Dynamically typed:** types belong to values, not variable names, and are checked while the program runs.
- **Strongly typed:** Python won't silently mix unrelated types. `"5" + 5` raises a `TypeError`.
- **Compiled to bytecode, then interpreted:** CPython, the standard version, does both steps when you run a script.
- **Large ecosystem:** it has a broad standard library, plus third-party packages installed with `pip`.

The main trade-off is speed. Pure Python is usually slower than Go or C for CPU-heavy work, but much automation spends its time waiting on networks and disks, where that matters less.

## Three kinds of errors

| Error | When it appears | Example |
|---|---|---|
| Syntax error | Before any line of the file runs | A missing `)` |
| Runtime error | While running, at the line that fails | `1 / 0` |
| Logic error | Never reported; the output is just wrong | `a + b / 2` for an average |

Logic errors are the most dangerous in automation, because the script appears to succeed.

## Concepts

- [ ] Running Python: scripts, the REPL, and the interpreter
- [ ] Variables, types, and type conversion
- [ ] Strings and f-strings
- [ ] Operators, comparisons, and conditionals
- [ ] Loops and iteration
- [ ] Functions, arguments, and scope
- [ ] Lists, tuples, sets, and dictionaries
- [ ] Errors, exceptions, and tracebacks
- [ ] Files, paths, JSON, and YAML
- [ ] Modules, packages, and virtual environments
- [ ] Classes and objects
- [ ] Command-line tools (`argparse`, exit codes, environment variables)
- [ ] Running commands and calling APIs (`subprocess`, HTTP requests)
- [ ] Logging and testing (`logging`, `pytest`)
