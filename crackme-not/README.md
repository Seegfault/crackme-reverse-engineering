# crackme-not

Author: Soulaimane FADL  
Summary: Understanding a name-dependent password check in a small assembly program

## Overview

This is a small statically linked x86-64 assembly program. It asks for a
name and then a password. Rather than comparing the password with a fixed
string, it makes the password depend on the name.

## How the check works

The program reads the name into a data buffer, then reads a second line for
the password. It uses the first eight bytes of the name as the source for
the check. In the comparison loop, each source byte is increased by five
and compared with the corresponding password byte:

```text
password[i] = name[i] + 5
```

The loop compares the characters in reverse order of traversal, but the
corresponding positions still match: the last password byte is checked
first, followed by the preceding bytes. The sample below uses an eight-byte
name so every checked byte is initialized by the name.

For example:

| Name byte | Add 5 | Required password byte |
|---|---:|---|
| `a` | `0x61 + 5` | `f` |
| `b` | `0x62 + 5` | `g` |
| `c` | `0x63 + 5` | `h` |
| `d` | `0x64 + 5` | `i` |
| `e` | `0x65 + 5` | `j` |
| `f` | `0x66 + 5` | `k` |
| `g` | `0x67 + 5` | `l` |
| `h` | `0x68 + 5` | `m` |

## Example answer

Use the name `abcdefgh` and the matching password `fghijklm`. The program's
success message is `Great H4x0r Skillz!!!!!`.

## Important check

The comparison loop runs backward over eight bytes. In simplified
disassembly terms, its central operation is:

```text
index = 7
while index >= 0:
    compare password[index] with name[index] + 5
    fail if they differ
    index -= 1
```

The reverse direction does not reverse the relationship between positions;
it only changes which comparison happens first. For `abcdefgh`, the final
comparison is `h + 5 == m`, and the first comparison is `a + 5 == f`.

## Running the example

The program uses separate input reads for the name and password. When
testing through a pipe, a short pause keeps the first read from consuming
both lines at once:

```sh
{ printf 'abcdefgh\n'; sleep 0.1; printf 'fghijklm\n'; } | ./hello
```

It printed:

```text
Please enter your name: \0Hello abcdefgh\0Enter your Password: \0Great H4x0r Skillz!!!!!
```

Here, `\0` marks embedded NUL bytes in the captured output; those are not
literal backslash characters printed by the program.

The process returned status 112 after printing the success text. That
unusual exit status is recorded as observed; it does not change what the
comparison accepted.

## Tools used

- `file` — identify the executable format
- `objdump` — follow the two reads and the byte-by-byte comparison
