# Ghost_micky23310

Author: Soulaimane FADL  
Summary: Initial static inspection of a stripped Windows PE

## Overview

This folder contains a stripped 64-bit Windows PE executable. It has very
few useful printable strings, so a basic strings scan does not reveal a
password.

## What the code suggests

The disassembly contains indirect calls and repeated synchronization and
timing-related logic. That is not the shape of a straightforward
`strcmp(input, "password")` check. Because symbols are stripped and the
program uses Windows-specific behavior, the Linux command-line tools used
for the other ELF challenges do not provide enough context to identify the
accepted input reliably.

I have not derived a verified password from this static pass. I am leaving
the answer open instead of treating a random string or a code fragment as
the solution.

## Next analysis step

A Windows-aware disassembler can help recover function boundaries and
follow the indirect calls. Any dynamic investigation should be done in an
isolated test environment.

## Execution status

This PE was not run in the Linux test environment. No answer or output is
claimed from execution.

## Tools used

- `file` — identify the PE32+ architecture
- `strings` — check for readable messages
- `objdump` — inspect the stripped code and imports
