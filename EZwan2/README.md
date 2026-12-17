# EZwan2

Author: Soulaimane FADL  
Challenge author: DirkD  
Summary: Reversing a nibble lookup hidden in the argument check

## Overview

EZwan2 is a stripped x86-64 Linux program. It takes its key as a
command-line argument and prints a congratulations message when the check
passes. There is no need to guess at random: the program constructs the
expected characters from a number and its own success message.

## Getting oriented

I first checked the file and its printable strings:

```sh
file EZwan2
strings -a EZwan2
```

The strings include:

```text
Checking Password: %s
Wrong Password , please try again!
Congratulations you did it!
Usage: <key> (Try to find the password , not just patching.)
```

This tells us the input is an argument, and also gives us a likely place to
look for the characters used in the check. The binary is stripped, so names
like `main` are not shown by `nm`. I disassembled the executable instead:

```sh
objdump -d -M intel EZwan2
```

The program entry code eventually calls the main routine at address
`0x11c9` in this file. PIE can relocate addresses when the program is loaded,
but offsets within the file are still useful while reading this
disassembly.

## How the key is checked

The routine first checks that `argc == 2`. It then gets the argument length
with `strlen` and rejects it if the length is greater than 8.

Next, the program initializes a 32-bit value:

```text
0x32b6e514
```

The loop runs eight times. During each pass it:

1. Keeps only the low four bits of the value with `and ..., 0xf`.
2. Uses that number as an index into `Congratulations you did it!`.
3. Compares that message character with the current input character.
4. Shifts the value right by four bits to prepare the next index.

Keeping the low four bits is the same as taking the last hexadecimal digit.
Taking the digits from right to left gives:

```text
0x32b6e514  ->  4, 1, 5, 14, 6, 11, 2, 3
```

The string indexes are zero-based, so index 0 is `C`. Looking up each
position produces:

| Pass | Index | Character from the success message |
|---:|---:|:---:|
| 1 | 4 | `r` |
| 2 | 1 | `o` |
| 3 | 5 | `a` |
| 4 | 14 | `s` |
| 5 | 6 | `t` |
| 6 | 11 | `i` |
| 7 | 2 | `n` |
| 8 | 3 | `g` |

The eight required characters are therefore:

```text
roasting
```

## The length-check quirk

The length test and comparison loop do not agree. The program rejects
anything longer than eight characters:

```text
strlen(key) <= 8  -> continue
strlen(key) > 8   -> print wrong-password message and exit
```

The loop compares exactly eight bytes, so the accepted key is precisely
`roasting`. There is no room for a suffix: adding one makes the input longer
than eight characters and takes the early failure path.

The loop walks through the low nibble of `0x32b6e514`, then shifts that
value right by four bits on each pass. It uses each nibble as an index into
`Congratulations you did it!`.

## Answer

The complete argument is:

```text
roasting
```

## Important disassembly (simplified)

The immediate initializes the nibble sequence. `success_text` and `key`
below are readable aliases for addresses in the original listing:

```asm
mov    DWORD PTR [rbp-0x38], 0x32b6e514
...
and    eax, 0xf
movzx  edx, BYTE PTR [success_text+rax]
cmp    dl, BYTE PTR [key+index]
...
shr    DWORD PTR [rbp-0x38], 4
```

The loop bound is seven, so it checks indexes 0 through 7. The earlier
length branch rejects strings longer than eight before this loop starts.

## Running the program

In the restricted test container, the exact key succeeded:

```sh
./EZwan2 roasting
```

Output:

```text
Checking Password: roasting
Congratulations you did it!
```

The longer candidate from the earlier draft was tested too and failed:

```sh
./EZwan2 roasting1
```

It printed `Wrong Password , please try again!`. This corrects the earlier
length interpretation.

## Success output

The success path prints:

```text
Congratulations you did it!
```

## Tools used

- `file` — identify the executable format
- `strings` — find the messages and usage text
- `objdump` — follow the length test and eight-pass lookup loop
