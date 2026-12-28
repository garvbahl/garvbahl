# RPN calculator

A data structures course project by Garv Bahl, in C++.

A calculator and small command language that uses Reverse Polish Notation, where the operator comes after the numbers:
`3 4 +` instead of `3 + 4`. It supports:

- whole-number arithmetic and comparisons
- true and false values, and `if` with two branches
- blocks of commands in braces that can be stored and run later
- running commands from a file, including files that call themselves, which allows recursion

## How it fits together

```text
typed commands or a file ──► RPNCalc (reads each word) ──► DatumStack (holds the values)
                                  │
                                  └─ { ... } ──► parser (reads a whole block, even when nested)
```

- `RPNCalc.cpp` reads each command and runs it.
- `DatumStack.cpp` is the stack, built on a C++ vector.
- `parser.cpp` reads a block in braces, keeping track of blocks inside it.
- `Datum.h`, which holds one number, true/false value or block, was provided by the course, as was the `fib.cyl` example.

## What I learned

| Skill | How I used it |
|---|---|
| **Stacks** | Built a stack class and used it to evaluate every expression |
| **Parsing** | Read nested blocks by counting opening and closing braces |
| **How interpreters work** | Used one command loop for typed input, stored blocks and files, which makes branching and recursion possible |
| **Class design** | Split the stack, the parser and the calculator into separate parts |
| **Error handling** | Reported problems such as an empty stack, a wrong type or division by zero |

## Use it

```bash
chmod +x CalcYouLater
./CalcYouLater
```

Then type commands:

```text
3 4 + print
3 4 < { #t } { #f } if print
quit
```

This prints `7`, then `#t`.

The included `CalcYouLater` program is built for 64-bit Linux. Rebuilding it with `make CalcYouLater` also needs the
course's compiled `Datum.o`, which is not in this repo.
