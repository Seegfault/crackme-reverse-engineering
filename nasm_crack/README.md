# nasm_crack

Author: Soulaimane FADL  
Summary: Comparing the input with a stored NASM password

## Overview

This is a small x86-64 Linux program written in assembly. It prints a
prompt, reads input, and compares 11 bytes against a password stored in its
data section.

## Following the assembly

The program reads up to 16 bytes into the input buffer. It then uses
`repe cmpsb` with a count of 11 to compare the input against the address
labelled `passwd`. The data section shows the bytes at that address:

```text
supersecret
```

The comparison count is 11, matching the length of that text. If the bytes
match, the program calls the success routine, which prints `Correct!`.

## Important disassembly

After the read, the program sets a count of eleven and compares the input
with the stored password:

```asm
mov    ecx, 0xb
cld
repe   cmpsb
jne    wrong
call   correct
```

`repe cmpsb` advances both pointers while the bytes match and the count is
nonzero. A mismatch selects the failure routine.

## Answer

```text
supersecret
```

## Running the answer

The isolated run supplied the password followed by a newline:

```sh
printf '%s\n' 'supersecret' | ./nasm_crack
```

The program printed `Correct!`. Its prompt contains an embedded NUL byte,
which is invisible in an ordinary terminal capture.

## Tools used

- `file` — identify the ELF format
- `objdump -D -M intel` — inspect the read, comparison, and success routine
- `objdump -s -j .data` — read the stored password bytes
