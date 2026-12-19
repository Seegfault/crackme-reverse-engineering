# InputPrinter

Author: Soulaimane FADL  
Summary: Identifying the input-size bug in a simple printer

## Overview

This is a small local binary challenge, but it does not have a password
check. Its behavior is to read input and print it back.

## What the code does

The disassembly shows a stack buffer with room for 64 bytes. The program
then calls `read` with a maximum length of 255 bytes, without first limiting
the request to the size of that buffer. It subsequently prints the buffer
using the fixed format string `you wrote: %s`.

The mismatch between the buffer capacity and the read limit is a
stack-buffer overflow. The `%s` format itself is fixed, so the print call is
not a user-controlled format-string operation. This writeup stays at the
level of identifying the bug; it does not include a payload or instructions
for redirecting execution.

## Safer implementation

The read size should be no greater than the buffer capacity, and the code
should ensure that the bytes are null-terminated before treating them as a
C string. Better still, use an input routine that tracks the buffer size and
handles errors explicitly.

## Execution status

I did not run this program. The input-size mismatch is visible in the
disassembly and does not need a long input or a crash demonstration to
establish the bug. This writeup intentionally does not include an overflow
string or instructions for controlling execution.

## Tools used

- `file` — identify the executable and debug information
- `strings` — locate the prompt
- `objdump` — inspect the buffer and `read` length
