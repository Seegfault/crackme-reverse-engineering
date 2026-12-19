# noprelo

Author: Soulaimane FADL  
Summary: Recovering the argument check and spotting an unreachable success gate

## Overview

The executable is an x86-64 Linux ELF. It has a small hidden string check
and an anti-debug-style `ptrace` call. Static analysis also reveals a
problem with the success gate: the return value expected from `ptrace`
does not match the result that this request normally produces.

## Argument check

The hidden comparison uses `strncmp` for 14 bytes against the data at
address `0x2004`. Those bytes spell:

```text
__gmon_start__
```

The comparison is only a 14-byte prefix check, so the argument must begin
with that string. The main routine also checks that `argc` is 2, meaning one
argument after the executable name.

## Why the advertised success path is questionable

The program constructs the request value 0 and calls `ptrace` with the
arguments used for `PTRACE_TRACEME`. It then compares the return value with
`0x539` (1337). On Linux, this request normally returns 0 when it succeeds
and -1 on failure; it does not return 1337.

As a result, the success path that prints `Good!` appears unreachable under
ordinary `ptrace` behavior, even when the argument prefix is correct. The
argument check can be recovered, but it is not enough by itself to make the
program print its success message.

## Result

The recovered argument prefix is `__gmon_start__`. I cannot claim a
complete successful run from the static checks because the separate
`ptrace` comparison appears inconsistent with the API's return values.

## Important disassembly

The main routine calls `strncmp` for the argument prefix, then calls
`ptrace` and compares its result with `0x539`. `bad` is a descriptive
branch label:

```asm
call   strncmp
test   eax, eax
jne    bad
...
call   ptrace
cmp    eax, 0x539
jne    bad
```

The success path therefore requires the tracing call to return 1337, which
does not match the normal Linux `PTRACE_TRACEME` result.

## Running the recovered prefix

The isolated test used:

```sh
./noprelo __gmon_start__
```

It printed:

```text
Bad!
```

The prefix passes the first check, but the later `ptrace` comparison does
not pass in this environment.

## Tools used

- `strings` — identify the `Good!` and `Bad!` messages
- `objdump` — decode the string prefix and trace the `ptrace` comparison
