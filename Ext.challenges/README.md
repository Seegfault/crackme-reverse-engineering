# Ext.challenges — xordemo

Author: Soulaimane FADL  
Challenge author: Exxtra12  
Summary: Recovering a password from a byte-by-byte XOR check

## Overview

This is a small x86-64 Linux crackme. It expects one command-line argument,
then prints either `Jackpot` or `fail`. The check looks more complicated in
assembly than it is: each password byte is XORed with a known string, and the
result is compared with a short byte sequence in the program.

## First look

I checked the file type and its symbols:

```sh
file xordemo
nm -C xordemo
```

The file is an ELF 64-bit executable and has not been stripped. That means
function names are still available. In particular, `nm` shows
`checkPassword`, so I used `objdump` to see how `main` calls it and what the
function checks:

```sh
objdump -d -M intel --disassemble=main xordemo
objdump -d -M intel --disassemble=checkPassword xordemo
```

## Program flow

At the start of `main`, the program compares `argc` with 2. Remember that
`argc` counts the program name too, so 2 means one password argument:

```text
./xordemo <password>
```

If the count is wrong, it prints `Need exactly one argument.` Otherwise,
`argv[1]` is passed to `checkPassword`. A nonzero return value leads to
`Jackpot`; zero leads to `fail`.

## Reversing the check

Inside `checkPassword`, the program builds the string `badbeef12` on the
stack. In the disassembly it is written using integer constants. Since
x86-64 is little-endian, the bytes appear in memory in the reverse order
from how the constant is normally written. For example, the immediate
`0x3166656562646162` is stored as:

```text
62 61 64 62 65 65 66 31
 b  a  d  b  e  e  f  1
```

The next store adds the final `2` and a null terminator. The function also
builds the following encoded byte sequence:

```text
10 14 0a 05 0c 17 0a 02 06
```

For each position, it calculates:

```text
encoded_byte = password_byte XOR text_byte
```

The key idea is that XOR reverses itself:

```text
(password_byte XOR text_byte) XOR text_byte = password_byte
```

So the password is `encoded_byte XOR text_byte`. Here is the full calculation:

| Text byte | Encoded byte | Password byte |
|---|---:|---|
| `b` (`0x62`) | `0x10` | `r` (`0x72`) |
| `a` (`0x61`) | `0x14` | `u` (`0x75`) |
| `d` (`0x64`) | `0x0a` | `n` (`0x6e`) |
| `b` (`0x62`) | `0x05` | `g` (`0x67`) |
| `e` (`0x65`) | `0x0c` | `i` (`0x69`) |
| `e` (`0x65`) | `0x17` | `r` (`0x72`) |
| `f` (`0x66`) | `0x0a` | `l` (`0x6c`) |
| `1` (`0x31`) | `0x02` | `3` (`0x33`) |
| `2` (`0x32`) | `0x06` | `4` (`0x34`) |

For the first character:

```text
0x10 XOR 0x62 = 0x72 = 'r'
```

Repeating that for all nine bytes gives `rungirl34`. The final comparison
uses the encoded sequence's string length, which is nine bytes. Therefore,
those first nine characters must match; extra characters after them are not
part of the comparison.

## Answer

```text
rungirl34
```

Try it with:

```sh
./xordemo rungirl34
```

The success branch prints:

```text
Jackpot
```

## Important disassembly

The function constructs the plaintext and encoded byte arrays on the stack,
then performs the bytewise transform. The core loop is:

```asm
78c: movzx  ecx, BYTE PTR [rbp+rax*1-0x36]
791: mov    eax, DWORD PTR [rbp-0x3c]
794: movsxd rdx, eax
797: mov    rax, QWORD PTR [rbp-0x48]
79b: add    rax, rdx
79e: movzx  eax, BYTE PTR [rax]
7a1: xor    ecx, eax
7a3: mov    edx, ecx
7a5: mov    eax, DWORD PTR [rbp-0x3c]
7a8: cdqe
7aa: mov    BYTE PTR [rbp+rax*1-0x22], dl
```

After the loop, it calculates the encoded array's length and passes that
length to `strncmp`:

```asm
lea    rax, [rbp-0x2c]
mov    rdi, rax
call   strlen
mov    rdx, rax
...
call   strncmp
test   eax, eax
setne  al
```

The return value is used by `main` to select `Jackpot` or `fail`.

## Running the accepted input

The isolated run used:

```sh
./xordemo rungirl34
```

It printed:

```text
Jackpot
```

The process returned status 1 after printing this success message; that
exit status is also observed and does not change the printed result.

## Tools used

- `file` — identify the executable format
- `nm` — locate the named check function
- `objdump` — follow the argument and XOR comparison
