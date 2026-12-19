# PowerFul_Crackme

Author: Soulaimane FADL  
Summary: Undoing a ten-character rotation before a comparison

## Overview

This program reads ten characters one at a time. It rearranges them into a
second buffer and compares that buffer with a ten-byte string assembled on
the stack.

## Reconstructing the target

The stack constants are stored little-endian. Reading their bytes in
memory order gives:

```text
bpfajgobiw
```

The rearrangement loop places input bytes 7 through 9 at output positions
0 through 2. It places input bytes 0 through 6 at output positions 3
through 9:

```text
output = input[7:10] + input[0:7]
```

To reverse that operation, move the target's first three characters to the
end and put the rest at the front:

```text
input = ajgobiw + bpf
```

## Answer

```text
ajgobiwbpf
```

This satisfies the ten byte comparisons and takes the congratulations
branch. The program's output format wraps the supplied text in
`WatadCTF{...}`, so the generated value is:

```text
WatadCTF{ajgobiwbpf}
```

## Important disassembly

The comparison loop checks ten output positions. Its loop bound is:

```asm
123e: add    DWORD PTR [rbp-0xc], 1
1242: cmp    DWORD PTR [rbp-0xc], 9
1246: jle    1213
```

Before that, the rearrangement loop processes input indexes 0 through 6,
placing them at output indexes 3 through 9. It then processes indexes 7
through 9, placing them at output indexes 0 through 2. Rotating the target
string by three bytes reconstructs the original input.

## Running the answer

The isolated run used:

```sh
printf '%s\n' 'ajgobiwbpf' | ./PowerFul_Crackme
```

The program reads from standard input and printed:

```text
The magic string: Congratulations, correct flag!
The flag is: WatadCTF{ajgobiwbpf}
```

## Tools used

- `objdump` — inspect the stack constants, character reads, and rearrangement
- Python — reverse the ten-byte rotation
