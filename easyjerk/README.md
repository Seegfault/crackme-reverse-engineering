# easyjerk

Author: Soulaimane FADL  
Summary: Inverting an eight-byte serial transformation

## Overview

This program reads a serial from standard input and checks that it is eight
characters long. Each byte is transformed using its position before being
compared with a small array of constants.

## Reversing the transformation

For index `i`, the program computes:

```text
transformed = ((signed_input_byte XOR (i + 7)) + 13) AND 0x7f
```

The expected transformed values are:

```text
58 6e 60 6b 7b 56 66 75
```

To reverse the check, subtract 13 from each target (keeping the low seven
bits), then XOR with `i + 7`. For example, the first byte is:

```text
((0x58 - 13) AND 0x7f) XOR 7 = 0x4c = 'L'
```

Repeating that for all eight positions gives:

```text
LiZTeETf
```

The candidate is case-sensitive. Changing the capital `Z`, `T`, or `E`
changes the transformed byte and fails the comparison.

## Important disassembly

`main` delegates the check to `check_serial` and chooses the output from
its return value. `invalid_serial` is a descriptive branch label:

```asm
call   check_serial
test   eax, eax
je     invalid_serial
; nonzero result: print "Access Granted! Welcome!"
```

Inside the check, each byte is XORed with its position-dependent value,
then offset by 13 and masked to seven bits. The loop checks all eight
positions.

## Answer

Enter `LiZTeETf` when the program prompts for a serial. The accepted path
prints `Access Granted! Welcome!`.

## Running the answer

The isolated test supplied the serial on standard input:

```sh
printf '%s\n' 'LiZTeETf' | ./easyjerk
```

Output:

```text
Access Granted! Welcome!
```

## Tools used

- `objdump` — inspect the transform and the expected byte array
- Python — invert the per-character operation
