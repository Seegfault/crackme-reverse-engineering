# Weird

Author: Soulaimane FADL  
Summary: Identifying a packed executable and documenting the current limit

## Overview

The file in this folder is an x86-64 Linux executable, but it has no ELF
section-header table. Its first visible data includes the `UPX!` marker,
which is a strong sign that it is UPX-packed.

## Why the normal analysis stopped

`strings` returns mostly short fragments rather than the program's
messages, and a normal section-based disassembly is not available. That is
consistent with the executable being packed: the original program code and
data are not laid out as ordinary ELF sections for these tools to inspect.

No UPX unpacker was available in the current environment. I therefore did
not claim a password or flag, and I did not execute the binary.

## Result

The verified finding is the packer identification. Recovering the actual
check requires unpacking the file and then analyzing the original code.

## Execution status

The binary was not run. Its packed state means a normal static pass cannot
establish what it does after unpacking, and execution is not needed to
support the UPX identification.

## Tools used

- `file` — identify the ELF and missing section table
- `strings` — inspect the visible fragments
- `objdump` — confirm the section information is unavailable
