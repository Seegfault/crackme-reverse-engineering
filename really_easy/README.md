# really_easy

Author: Soulaimane FADL  
Summary: Matching the password read by `scanf`

## Overview

This x86-64 Linux program reads a word into a 64-byte buffer and compares
it with a string in its read-only data.

## Reversing the check

The input format is `%41s`, so the program reads at most 41 non-whitespace
characters into the buffer. It then calls `strcmp` with the stored string
at address `0x201e`, which reads:

```text
iloveicecream
```

No transformation is applied. The comparison is an ordinary
null-terminated string comparison.

## Important disassembly (simplified)

The important path reads one bounded word and gives the result to
`strcmp`:

```asm
; scanf("%41s", input)
call   __isoc23_scanf
lea    rdi, [input]
lea    rsi, [expected_password]
call   strcmp
test   eax, eax
je     success
```

`strcmp` returns zero only when all characters match through the terminating
null byte.

## Answer

```text
iloveicecream
```

The success path prints `I love ice cream too!`.

## Running the answer

The isolated run used:

```sh
chmod +x simp-password
printf '%s\n' 'iloveicecream' | ./simp-password
```

The downloaded file may not have its executable bit set, so the first
command prepares it to run.

Output:

```text
Enter password: I love ice cream too!
```

## Tools used

- `strings` — locate the prompt, stored password, and result messages
- `objdump` — confirm the `scanf` format and `strcmp` call
