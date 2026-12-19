# Sh4ll4

Author: Soulaimane FADL  
Summary: Tracing a `ptrace`-dependent, table-driven input check

## Overview

This x86-64 Linux program has an anti-debug check and a more involved
character-selection routine. Its data includes two similar strings:

```text
142x142x121x1424421
142x142x121x1424421x
```

The `ptrace` result selects which of those strings is used to size the
input read. The routine then uses each input character to select from one
of four embedded character tables and builds a second string for comparison.

## Following the table selection

The selector recognizes the characters `1`, `2`, `3`, and `4`. At a given
position, each one chooses the byte at that position from a different
embedded table. Other characters take a fallback path. The generated
string is compared with the user input using `strcmp`.

There are also special checks for the final character, and the `ptrace`
result affects the behavior. This makes the visible numeric strings
interesting clues, but they are not enough on their own to establish that
either one is an accepted password.

## Result

I have not confirmed a successful input from static inspection alone. In
particular, the two strings in the data appear to be used in the control
flow rather than serving as a direct, unconditional password comparison.
I am leaving the answer open rather than presenting an unverified string.

## Execution status

I did not run the binary. The input path depends on `ptrace` and a
table-driven selector, and static analysis has not established a safe,
verified input.

## Tools used

- `strings` — locate the two candidate strings and output messages
- `objdump` — inspect the `ptrace` branch, selectors, and final comparison
