# half-twins

Author: Soulaimane FADL  
Summary: Comparing matching first halves and different second halves

## Overview

This crackme takes two command-line strings. The checks describe the
relationship between them rather than requiring either one to match a
stored password.

## Conditions from the disassembly

Both strings must be longer than six characters. They must have the same
length, and the length must be even. The program then compares the first
half byte by byte and rejects a mismatch. In the second half, a matching
byte at any position is rejected.

So the strings must share their first half, while every corresponding
character in the second half must differ.

## Important disassembly

The disassembly has two comparison loops. The first rejects a differing
byte in the first half; the second rejects an equal byte in the second
half. In simplified form:

```text
for i in 0 .. length/2-1:
    require first[i] == second[i]
for i in length/2 .. length-1:
    require first[i] != second[i]
```

Both strings must also pass the preceding even-length and equal-length
checks. The loops compare corresponding positions; they do not sort or
rearrange the strings.

## Example answer

```text
./half-twins ABCD1234 ABCD5678
```

The strings are eight characters long. `ABCD` is shared, and each byte in
`1234` differs from the corresponding byte in `5678`.

## Running the example

The isolated run used:

```sh
./half-twins ABCD1234 ABCD5678
```

It printed:

```text
Abby & Gabby: yaayy!! nice job! :D
```

## Tools used

- `strings` — identify the messages describing the checks
- `objdump` — follow the length, parity, and byte-comparison loops
