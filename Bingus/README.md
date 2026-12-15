# Bingus

Author: Soulaimane FADL  
Summary: Solving a two-character sum check

## Overview

Bingus is a stripped x86-64 Linux executable that accepts one command-line
argument. The program makes a few simple checks, then adds the two input
bytes to a sum calculated from a string in its read-only data.

## Input checks

`argc` must equal 2, which means one argument after the executable name.
The argument must have exactly two characters, and those two bytes must be
equal. The only possible form is therefore two copies of the same character.

The string `This is a red herring` is used in the arithmetic. Its byte values
sum to 1919. The program starts its total at `0x66` and adds the argument's
two bytes. It compares the result with `0x8c5`:

```text
0x8c5 - 0x66 - 1919 = 224
224 / 2 = 112
112 = ASCII 'p'
```

The other nearby text, `This is not a red herring`, is not the string summed
by the loop.

## Answer

The accepted argument is:

```text
pp
```

The success path prints `Bingus survived`.

## Important check (simplified)

The program checks the argument count and string length, then compares the
two characters:

```asm
cmp    DWORD PTR [argument_length], 2
jne    fail
movzx  eax, BYTE PTR [argument]
cmp    al, BYTE PTR [argument+1]
jne    fail
```

The later loop adds the bytes of `This is a red herring`; it does not use
the other nearby phrase.

## Running the answer

The isolated run used:

```sh
chmod +x bingus
./bingus pp
```

The downloaded file may not have its executable bit set, so the first
command prepares it to run.

Output:

```text
Bingus survived
```

## Tools used

- `strings -tx` — map the strings to their addresses
- `objdump` — follow the argument checks and sum
- Python — add the string bytes and solve for the matching character
