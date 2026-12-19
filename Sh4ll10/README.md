# Sh4ll10

Author: Soulaimane FADL  
Summary: A pointer-based check rather than a normal password comparison

## Overview

This x86-64 Linux binary is unusual: its input format is built as `%p`, so
it reads a pointer-shaped value rather than a normal word. The code
subtracts a fixed byte from that value and makes an indirect call. A string
visible in the data section is not, by itself, proof of the accepted input.

## What the disassembly shows

The program constructs the `%p` format at runtime, reads a value, adjusts
it, and calls the resulting address. It also contains success and failure
functions and a stored string:

```text
er2rg2e1h94flagergjerj
```

The visible string is not directly used as a simple `strcmp` password in
the inspected main path. The call-and-check flow is different from the
ordinary serial checks in the other folders.

## Result

I have not recovered a verified input for this challenge. Because the
program interprets user input as an address and calls through it, this is
not a good candidate for a casual test on a normal machine. I am recording
the static behavior without supplying a pointer value or a control-flow
recipe.

## Execution status

I did not run the binary. The indirect call makes an ordinary trial input
unsafe, and no verified accepted input has been recovered. The visible
string is not enough to justify an execution attempt.

## Tools used

- `strings` — locate the stored text and result messages
- `objdump` — inspect the input format and indirect-call path
