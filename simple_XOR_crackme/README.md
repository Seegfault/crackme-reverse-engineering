# simple_XOR_crackme

Author: Soulaimane FADL  
Summary: Reversing four byte arrays and a final XOR

## Overview

This x86-64 Linux crackme accepts one command-line argument. It checks 16
bytes. For each position it XORs bytes from four arrays and then XORs the
result with `0x20` before comparing it with the corresponding input byte.

## Reversing the operation

The comparison in the loop is equivalent to:

```text
input[i] = array1[i] XOR array2[i] XOR array3[i] XOR array4[i] XOR 0x20
```

XOR is its own inverse, so the values can be calculated directly from the
four 16-byte blocks in `.rodata`. The resulting 16 characters are:

```text
ABC&E@GH98K51NOP
```

For example, the first input byte is the XOR of the first byte from each
block and `0x20`; repeating that calculation for indexes 0 through 15
reconstructs the full key.

## Important disassembly

The loop loads the same position from each of four constant blocks, applies
the XOR operations, and compares that byte with the corresponding argument
byte. Algebraically, the comparison is:

```text
expected[i] = block1[i] XOR block2[i] XOR block3[i] XOR block4[i] XOR 0x20
```

Because XOR is reversible, XORing the blocks together is enough to recover
the value required at each index. The routine checks all 16 positions.

## Answer

```text
ABC&E@GH98K51NOP
```

The success message is `Pass valid!`.

## Running the answer

The isolated run used:

```sh
chmod +x crackme
./crackme 'ABC&E@GH98K51NOP'
```

The downloaded file may not have its executable bit set, so the first
command prepares it to run.

Output:

```text
Pass valid!
```

## Tools used

- `objdump` — inspect the loop and the four constant blocks
- Python — apply the bytewise XOR calculation
