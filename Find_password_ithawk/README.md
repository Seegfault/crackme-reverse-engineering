# Find password

Author: Soulaimane FADL  
Challenge author: ithawk  
Summary: Reversing a character transform and understanding the anti-debug check

## Overview

This x86-64 Linux crackme asks for a password. It has two parts worth
understanding:

1. An early `ptrace` check that notices when the process is already being
   traced.
2. A simple transform that subtracts 10 from every input character before
   comparing it with data stored in the program.

The transform is reversible, so the expected password can be recovered
without guessing.

## Anti-debug check

The first relevant call in `main` is to `ptrace` with the
`PTRACE_TRACEME` request. On Linux, that request is zero. In a normal,
untraced process the call succeeds and returns zero. If another tracer is
already attached, the call fails; this program then prints:

```text
Debugger Detected
```

and exits before it asks for the password. This is why starting the program
under GDB can change its behavior. Static inspection identified the check;
I also tested the recovered input outside a debugger.

## Locating the password logic

The binary is not stripped, so `nm` shows the names `main` and `encrypt`.
I inspected both functions with:

```sh
file 'P@ssw0rd'
nm -C 'P@ssw0rd'
objdump -d -M intel --disassemble=main 'P@ssw0rd'
objdump -d -M intel --disassemble=encrypt 'P@ssw0rd'
```

After the anti-debug check, `main` sets up the encoded bytes, prints
`Enter a Password:`, and reads a whitespace-delimited string with `scanf`.
It passes the input buffer to `encrypt`, then calls `strcmp` to compare the
changed input with the encoded string.

## Reversing the transform

The loop in `encrypt` walks over the input until it reaches the null
terminator. For each character, the important instruction is:

```asm
lea ecx, [rax-0xa]
```

That subtracts decimal 10 (`0x0a`) from the current byte. In simple
pseudocode, the function does this:

```text
for each input byte:
    input byte = input byte - 0x0a
```

The encoded bytes are built in `main` from immediate values. Since the
machine is little-endian, I read the bytes in memory order, not the order
the multi-byte constants appear in the assembly:

```text
39 4a 3c 71 3d 5e 27 3a 68 2a
23 2a 64 3a 23 2b 4a 68 2a 39
29 23 27 2b 23 3e 29 27 42 73
```

The program subtracts `0x0a` from the user's input and compares that result
with these bytes. To get the original input, reverse the operation and add
`0x0a` to each stored byte:

| Stored byte | Add `0x0a` | Password character |
|---:|---:|:---:|
| `0x39` | `0x43` | `C` |
| `0x4a` | `0x54` | `T` |
| `0x3c` | `0x46` | `F` |
| `0x71` | `0x7b` | `{` |
| `0x3d` | `0x47` | `G` |
| `0x5e` | `0x68` | `h` |
| `0x27` | `0x31` | `1` |
| `0x3a` | `0x44` | `D` |
| `0x68` | `0x72` | `r` |
| `0x2a` | `0x34` | `4` |

For example, the first four bytes become `CTF{`. Continuing the same
calculation for all 30 bytes gives:

```text
CTF{Gh1Dr4-4nD-5Tr4C3-15-H31L}
```

This result also makes sense with the transform: subtracting 10 from the
first four password characters gives `0x39 0x4a 0x3c 0x71`, the first four
bytes stored in the binary.

## Important disassembly (simplified)

The loop loads the current byte and subtracts `0x0a`. `input+index` is a
readable alias for the stack-relative address in the listing:

```asm
movzx  eax, BYTE PTR [input+index]
lea    ecx, [rax-0xa]
...
mov    BYTE PTR [input+index], cl
```

Once transformed, the buffer is compared with the encoded data using
`strcmp`. Before this routine, `main` checks the result of
`ptrace(PTRACE_TRACEME, ...)`; an attached debugger causes the early
`Debugger Detected` exit instead.

## Running the answer

In the restricted test container, this input reached the success branch:

```sh
printf '%s\n' 'CTF{Gh1Dr4-4nD-5Tr4C3-15-H31L}' | ./P@ssw0rd
```

Output:

```text
Enter a Password: Congrats, Access Granted!!
```

Running under a debugger may change the result because of the tracing
check.

## Answer

Enter this password when prompted:

```text
CTF{Gh1Dr4-4nD-5Tr4C3-15-H31L}
```

The success branch prints:

```text
Congrats, Access Granted!!
```

## Tools used

- `file` and `nm` — identify the binary and relevant functions
- `objdump` — follow the anti-debug call and character transform
- A byte table — reverse the subtraction without modifying the executable
