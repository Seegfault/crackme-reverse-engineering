# Just_In_Time

Author: Soulaimane FADL  
Summary: Reversing a time-dependent 15-character check

## Overview

This x86-64 Linux program reads a 15-character line and checks a number of
individual positions. The check is time-dependent: it gets the current
`struct tm` and uses the seconds field to choose a shift amount.

## Finding the shift

The code reduces the current seconds value to a value from 0 to 2:

```text
shift = (tm_sec % 10) % 3
```

Since `tm_sec` is between 0 and 59, this is equivalent to `tm_sec % 3`.
Several password characters are left-shifted by this amount and compared
with constants. Other positions are checked directly or multiplied by
four.

For the case `tm_sec % 3 == 1`, the checks give these constraints:

| Index | Required byte |
|---:|:---|
| 0 | `%` |
| 1 | `d` |
| 2 | `j` |
| 3 | `k` |
| 4 | `(` |
| 5 | `9` |
| 6 | `^` |
| 7 | `{` |
| 8 | `.` |
| 9 | `f` |
| 10 | `@` |
| 11 | `1` |
| 12 | `F` |
| 13 | `4` |
| 14 | not checked |

This gives a valid-looking candidate for that particular seconds value:

```text
%djk(9^{.f@1F4A
```

The last `A` is only a filler byte; the length check requires 15 characters
but the character checks stop at index 13.

## Important timing detail

The candidate above applies only while the current second is congruent to
1 modulo 3. The other two cases produce different byte constraints, some
of which are not printable ASCII. The binary therefore does not have one
time-independent text password.

## Execution status

I did not run the candidate. It only applies when the seconds value used by
the program is congruent to 1 modulo 3, and the time can change between
checking the clock and entering the input. Treat it as a static derivation,
not a recorded successful run.

## Tools used

- `objdump` — inspect the time call, length test, and indexed comparisons
- `readelf` — identify the `struct tm` value used by the checker
