# argc

Author: Soulaimane FADL  
Summary: Checking the number and equality of command-line arguments

## Overview

This is a small x86-64 Linux crackme. It expects two arguments after the
program name, then compares those arguments with `strcmp`.

## Following `main`

The first check compares `argc` with 3. The executable itself counts as one
argument, so the command must contain two more:

```text
./argc <first> <second>
```

The program then passes `argv[1]` and `argv[2]` to `strcmp`. A zero result
branches to `correct! (`; a nonzero result prints `wrong passwords...`.
From the assembly, the intended condition appears to be two identical
arguments.

## Important disassembly

The branch names below are explanatory labels for the corresponding
addresses in the binary.

```asm
cmp    edi, 0x3             ; program name plus two arguments
jne    wrong_argument_count
mov    rdi, [rsi+0x8]       ; argv[1]
mov    rsi, [rsi+0x10]      ; argv[2]
call   strcmp
test   eax, eax
je     correct
```

## Run check and discrepancy

```sh
chmod +x argc
./argc hello hello
```

The downloaded file may not have its executable bit set, so the first
command prepares it to run. I tried this and several other argument counts
in the restricted container.
Each invocation printed the argument-count error, including the form above.
That conflicts with the `cmp edi, 0x3` instruction, so the intended result
is clear from the disassembly but is not verified for this copy of the
binary. I am recording the discrepancy instead of claiming a successful
run.

## Tools used

- `file` — identify the executable format
- `objdump` — follow the argument-count and string-comparison checks
