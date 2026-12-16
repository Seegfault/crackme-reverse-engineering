# easy_reverse

Author: Soulaimane FADL  
Summary: Finding the conditions for the displayed flag

## Overview

This x86-64 Linux program takes one argument and prints it inside
`flag{...}` when a couple of basic checks pass.

## Checks

The program requires exactly one argument after the executable name. It
then checks that the argument is exactly 10 characters long and that
character index 4 is `@`. No other character values are checked.

That means this challenge accepts many inputs. One example is:

```text
abcd@12345
```

It has 10 characters, and the fifth character is `@`.

## Answer

Run the program with `abcd@12345` as the argument. The output format is:

```text
flag{abcd@12345}
```

This is a generated display string, not a separately stored flag recovered
from the executable.

## Important disassembly

After checking that there is exactly one user argument, the routine checks
the length and the fifth byte. In simplified form, those comparisons are:

```text
require strlen(argv[1]) == 10
require argv[1][4] == '@'
printf("flag{%s}\n", argv[1])
```

The other nine characters are not compared with constants.

## Running the example

The isolated run used:

```sh
./rev50_linux64-bit 'abcd@12345'
```

It printed:

```text
Nice Job!!
flag{abcd@12345}
```

## Tools used

- `strings` — locate the usage and output messages
- `objdump` — confirm the argument count, length, and character checks
