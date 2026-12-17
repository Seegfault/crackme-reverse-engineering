# Election

Author: Soulaimane FADL  
Summary: A randomized program with anti-debug checks, not a fixed-key crackme

## Overview

Static inspection of this Linux executable did not reveal a password prompt
or a single key to recover. Its main behavior is an election simulation:
it seeds the pseudo-random number generator from the current time, generates
candidate vote totals, and ranks the results.

## What the binary checks

The program also checks whether `LD_PRELOAD` is set and calls `ptrace`.
Those checks affect whether execution continues, but they are not password
comparisons. The vote counts are time-dependent, so their exact output is
not a stable answer that can be derived as a fixed serial.

For a writeup, it is useful to separate the two ideas:

- The environment and tracing checks are anti-instrumentation behavior.
- The random vote generation is the main changing behavior.

Neither provides evidence of a fixed accepted key.

## Result

There is no static password answer to list for this build. The useful
reverse-engineering result is the program flow and the fact that its
randomized output depends on the run time.

## Execution status

I did not run the binary. This writeup makes no claim about a particular
vote result or a successful runtime path; those values change with the
clock, and the tracing/environment checks add unrelated execution behavior.

## Tools used

- `strings` — inspect the messages
- `objdump` — follow the environment, tracing, and random-number calls
