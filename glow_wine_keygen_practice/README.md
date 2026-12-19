# glow_wine_keygen_practice

Author: Soulaimane FADL  
Summary: Satisfying a key length, position, and byte-sum check

## Overview

The program accepts one key as a command-line argument. Its checks are
simple arithmetic rather than a comparison against one complete string.

## Key conditions

The key must:

1. Be exactly 5 characters long.
2. Have `@` as its second character (index 1).
3. Have a byte sum of 300 across characters at indexes 2, 3, and 4.

The first and third checks leave room for multiple valid keys. Choosing
`d` for each of the last three bytes gives `100 + 100 + 100 = 300`.

## Example answer

```text
x@ddd
```

The first character is not restricted by the observed checks. The success
message is `nice one! Now, can you keygen me?`.

## Important disassembly

The final sum check adds the three selected bytes and compares the total
with decimal 300 (`0x12c`). `success` is a descriptive branch label:

```asm
add    eax, edx
cmp    eax, 0x12c
je     success
call   sorrybro
```

Earlier checks enforce the length and the `@` at index 1. This is why
`x@ddd` works: the last three bytes contribute 300, while `x` is just a
filler for the unrestricted first position.

## Running the example

The isolated run used:

```sh
./glowwine 'x@ddd'
```

It printed:

```text
nice one! Now, can you keygen me?
```

## Tools used

- `objdump` — inspect the length, fixed-byte, and sum comparisons
- Python — check the arithmetic for an example key
