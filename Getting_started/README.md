# Getting_started

Author: Soulaimane FADL  
Summary: Reconstructing a string from incremented character values

## Overview

This x86-64 Linux crackme takes a command-line argument. It builds a short
string in heap memory by starting with six character codes and incrementing
each one repeatedly.

## Reconstructing the string

The initial low bytes are:

| Initial value | Character |
|---:|:---:|
| `0x6e` | `n` |
| `0x60` | `` ` `` |
| `0x5e` | `^` |
| `0x6d` | `m` |
| `0x60` | `` ` `` |
| `0x6f` | `o` |

The loop increments each value five times. The resulting bytes are:

```text
n + 5 = s
` + 5 = e
^ + 5 = c
m + 5 = r
` + 5 = e
o + 5 = t
```

The program copies those six bytes into a null-terminated string and
compares the result with the argument using `strcmp`.

## Important disassembly

The setup uses a byte array and a small increment loop. The essential
operation can be written as:

```asm
mov    BYTE PTR [buffer+index], initial_byte
...
add    BYTE PTR [buffer+index], 1
cmp    index, 5
jle    increment_loop
```

Each stored byte is incremented five times before the final
`strcmp(buffer, argv[1])` check. The readable text `secret` is therefore
constructed at runtime rather than stored as one contiguous password.

## Answer

```text
secret
```

For example, `./getting_started secret` reaches the `Welcome.` message.

## Running the answer

The isolated run used:

```sh
./getting_started secret
```

Output:

```text
Welcome.
```

## Tools used

- `objdump` — follow the initialized values, increment loop, and comparison
- `strings` — locate the success and denial messages
