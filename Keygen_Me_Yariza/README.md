# Keygen_Me_Yariza

Author: Soulaimane FADL  
Summary: Meeting four indexed character checks

## Overview

This x86-64 Linux program takes a command-line argument and examines four
fixed positions. It does not check the other characters or compare the
entire input with a stored serial.

## Conditions

The checker requires:

| Zero-based index | Required character |
|---:|:---:|
| 4 | `@` |
| 6 | `-` |
| 9 | `l` |
| 15 | `?` |

The code reads these positions directly and does not perform a full length
check. The argument must simply be long enough to contain index 15.

## Important disassembly

The checker loads and compares the four indexed bytes directly:

```asm
add    rax, 0x4
movzx  eax, BYTE PTR [rax]
cmp    al, 0x40              ; '@'
...
add    rax, 0x6
cmp    al, 0x2d              ; '-'
...
add    rax, 0x9
cmp    al, 0x6c              ; 'l'
...
add    rax, 0xf
cmp    al, 0x3f              ; '?'
```

The mismatches are combined and tested before the success/failure branch.
This confirms that the other positions are fillers, not additional
constraints.

## Example answer

```text
AAAA@A-AAlAAAAA?
```

It is 16 characters long and satisfies all four comparisons. The remaining
characters are fillers.

## Running the example

The isolated run used:

```sh
./keygen.me 'AAAA@A-AAlAAAAA?'
```

It printed `Good job!` and then started a large ASCII donut animation.
Execution was stopped after a short time to keep the output bounded. The
successful check was observed; the animation is part of the program's
success path.

## Tools used

- `objdump` — inspect the indexed byte comparisons and success branch
