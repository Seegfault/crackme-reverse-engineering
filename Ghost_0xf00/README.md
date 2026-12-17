# Ghost_0xf00

Author: Soulaimane FADL  
Summary: Mapping the menu and obfuscated paths in a stripped ELF

## Overview

This stripped x86-64 Linux program is more involved than a normal
single-password crackme. Its main routine seeds the C pseudo-random number
generator from the current time, reads an integer choice, and dispatches
through a jump table.

## Program flow

The routine accepts menu values from 0 through 7. Values outside that range
take an error path. Each valid value selects a different code path, so the
input is acting as a menu choice rather than being compared with a stored
password.

One path processes a 200-byte data block using an XOR operation and prints
the result. The remaining choices call separate routines. The strings
visible in a normal `strings` scan are sparse, and the data tables and
indirect dispatch make it difficult to identify a single answer from the
text alone.

## Current result

The binary does not expose a conventional fixed key in the checks examined
so far. The randomized setup and multiple menu paths mean that a useful
writeup needs a deeper pass over the separate routines and their data. I
have not confirmed a flag or accepted password, so I am not listing a
speculative answer.

## Execution status

This challenge was not run. The separate menu paths have not all been
resolved, so there is no verified output to include yet.

## Tools used

- `file` and `strings` — identify the format and visible messages
- `objdump` — map the jump table and follow the static control flow
