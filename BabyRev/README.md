# BabyRev

Author: Soulaimane FADL  
Summary: Passing two checks and decoding the flag table

## Overview

This Linux crackme asks for a password and then a numeric secret code. The
password is stored as a plain string. After both checks pass, the program
decodes and prints a flag from an integer table.

## Password and code

The password is `Sup3rS3cr3tP455W0rd`. The program reads it with `fgets` and
compares it using `strcmp`.

It next reads an integer with `scanf("%d", ...)` and compares its value with
`0x539`. Converting that hexadecimal number to decimal gives:

```text
0x539 = 1337
```

So the two inputs are:

```text
Sup3rS3cr3tP455W0rd
1337
```

The stored password string includes a newline before its terminating NUL.
That matches the newline retained by `fgets` when the password is entered
normally and Enter is pressed.

## Decoding the flag

The table starts at `flag`, address `0x2060` in the file. The program walks
over 27 integer entries. At each index `i`, it calculates:

```text
character = (i + 0x69) XOR table[i]
```

The values are stored as 32-bit integers, but only the low byte of each
result is printed. The initial visible string elsewhere in the binary is a
decoy; it is not the table used by this loop.

Applying the operation to all entries gives:

```text
CTFlearn{W4s_1T_Th4T_H4rd?}
```

The loop increments its index and continues while the new value is at most
`0x1a`, so it emits 27 bytes, including the closing brace.

## Important disassembly

The numeric check compares the entered integer with `0x539`, decimal 1337.
After that, the password comparison is an ordinary `strcmp`:

```asm
1255: mov    eax, DWORD PTR [rbp-0x38]
1258: cmp    eax, 0x539
125d: je     1270
...
1270: lea    rax, [rbp-0x30]
1274: lea    rdx, [rip+0xeb3]        ; expected password
127b: mov    rsi, rdx
127e: mov    rdi, rax
1281: call   strcmp
1286: test   eax, eax
1288: jne    12df
```

The decode loop reads a table entry, combines it with the index plus
`0x69`, and prints the low byte:

```asm
12af: lea    rax, [rip+0xdaa]       ; flag table
12b6: mov    eax, DWORD PTR [rdx+rax]
12b9: mov    edx, eax
12bb: mov    eax, DWORD PTR [rbp-0x34]
12be: add    eax, 0x69
12c1: xor    eax, edx
12c3: mov    BYTE PTR [rbp-0x39], al
12c6: movsx  eax, BYTE PTR [rbp-0x39]
12ca: mov    edi, eax
12cc: call   putchar
```

## Answer

The logical password and code are `Sup3rS3cr3tP455W0rd` and `1337`. Once
both comparisons pass, the program prints the flag above.

## Run check and input caveat

The ordinary two-line input is:

```text
Sup3rS3cr3tP455W0rd
1337
```

In the restricted test container, ordinary line input passed both checks
and printed the decoded flag. A separate test with an embedded NUL directly
after the password failed: `strcmp` stops at that NUL, before the newline
present in the stored password string.

Verified run:

```sh
printf 'Sup3rS3cr3tP455W0rd\n1337\n' | ./babyrev
```

Output:

```text
Welcome to baby rev challenge
Input the password:

Input the secret code now:

Correct!
Here is your flag

CTFlearn{W4s_1T_Th4T_H4rd?}
```

## Tools used

- `strings` — locate prompts and the clear-text password
- `objdump` — inspect the comparisons and decoding loop
- `readelf` — map the table address to the read-only data
