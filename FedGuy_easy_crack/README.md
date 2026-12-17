# FedGuy easy crack

Author: Soulaimane FADL  
Challenge author: fedguy  
Summary: Finding the input that matches a stored SHA-256 digest

## Overview

This crackme reads a password from standard input. It does not keep the
password itself in the binary. Instead, it hashes the input with SHA-256,
converts the result into hexadecimal text, and compares it with a digest
stored in the program.

That means the digest alone does not tell us the password immediately. We
need a candidate input and then check whether its hash matches.

## Finding the check

The executable is an unstripped x86-64 Linux binary. I looked at its symbols,
the main routine, and the read-only data:

```sh
file crack
nm -C crack
objdump -d -M intel --disassemble=main crack
objdump -d -M intel --disassemble=bytes_to_hex crack
objdump -s -j .rodata crack
```

The imported functions give a useful outline of what happens:

```text
scanf  -> read the input
strlen -> find the input length
SHA256 -> calculate the digest
sprintf -> format digest bytes as hex
strcmp -> compare the result with the stored text
```

In `main`, the program reads the input and passes its bytes and length to
`SHA256`. The resulting digest is 32 bytes. `bytes_to_hex` formats each byte
using `%02x`, so each byte becomes two lowercase hexadecimal characters. The
final string is 64 characters long, followed by a null terminator.

The program then compares that string with the constant in `.rodata`:

```text
811eb81b9d11d65a36c53c3ebdb738ee303403cb79d781ccf4b40764e0a9d12a
```

If `strcmp` returns zero, the program prints `You win :)`. Any other digest
takes the `You lose :(` branch.

## Important disassembly

The relevant call sequence in `main` is:

```asm
call   __isoc23_scanf
call   strlen
call   SHA256
mov    esi, 0x20
call   bytes_to_hex
call   strcmp
test   eax, eax
```

The `0x20` argument is the 32-byte digest length. `bytes_to_hex` expands
those bytes into the 64-character string used by `strcmp`.

## Checking a candidate

SHA-256 is designed so that reversing a digest is not a practical way to
recover an arbitrary input. For this challenge, I tested a likely candidate
and compared its digest with the constant in the binary. The candidate
`chicken` gives an exact match:

```sh
printf %s chicken | sha256sum
```

Output:

```text
811eb81b9d11d65a36c53c3ebdb738ee303403cb79d781ccf4b40764e0a9d12a  -
```

I use `printf` instead of `echo` here because it writes no trailing newline.
A newline would change the bytes being hashed and produce a different
digest. The program itself reads a whitespace-delimited word, so the
newline used to finish terminal input is not part of the password.

The same check can be done with Python's standard library:

```python
import hashlib

candidate = b"chicken"
print(hashlib.sha256(candidate).hexdigest())
```

## Running or checking the answer

The digest was checked independently with the command above. The expected
interactive input is:

```text
chicken
```

The binary itself was not run in the isolated batch because this build
depends on OpenSSL's `libcrypto`, which is not included in the minimal
runtime image. The digest comparison is reproducible with the system
`sha256sum` or Python `hashlib`.

## Answer

Enter this at the prompt:

```text
chicken
```

The matching digest takes the success branch and prints:

```text
You win :)
```

## Tools used

- `file` and `nm` — identify the binary and imported functions
- `objdump` — inspect the hash, conversion, and comparison flow
- `sha256sum` or Python `hashlib` — check a candidate against the stored digest
