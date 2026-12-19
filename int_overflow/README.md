# int_overflow

Author: Soulaimane FADL  
Summary: Interpreting a 32-bit comparison after `atoi`

## Overview

This x86-64 Linux program reads a line with `scanf`, converts it with
`atoi`, then compares the resulting 32-bit integer with the constant
`0xdfdc1c3e`.

## Signed value

The comparison is against the 32-bit bit pattern `0xdfdc1c3e`. Interpreting
that pattern as a signed two's-complement integer gives:

```text
0xdfdc1c3e unsigned = 3755744318
0xdfdc1c3e signed   = -539222978
```

Because `atoi` returns an `int`, entering the signed decimal representation
is the clearest way to satisfy the comparison:

```text
-539222978
```

This is a signedness/representation detail; the assembly does not need an
integer overflow in order for the 32-bit value to match.

## Important disassembly (branch label descriptive)

The key is the immediate comparison after `atoi` returns an `int`:

```asm
call   atoi
cmp    eax, 0xdfdc1c3e
jne    incorrect_password
; equal bit pattern: print "Password Correct!!!"
```

The CPU compares the 32-bit value in `eax`. Reading the same bit pattern as
an unsigned decimal integer would be a different textual input, but it does
not make the comparison more informative.

## Answer

Enter `-539222978` at the prompt. The success path is selected when the
converted `int` has the bit pattern `0xdfdc1c3e`.

## Running the answer

The isolated run supplied the signed value:

```sh
chmod +x pass
printf '%s\n' '-539222978' | ./pass
```

The downloaded file may not have its executable bit set, so the first
command prepares it to run.

Output:

```text
input your password here: Password Correct!!!
```

## Tools used

- `objdump` — inspect the `atoi` call and comparison immediate
- Python — convert the 32-bit value to its signed representation
