# good_boy

Author: Soulaimane FADL  
Summary: Reading a password from two constant comparisons

## Overview

This stripped x86-64 Linux program reads one whitespace-delimited password
and prints either `Good boy!` or `Bad boy!`.

## Reversing the check

The input is read with the format `%255s`. The code compares the first four
bytes against the string `h4x0`, then checks that the following two bytes
are `r` and the string terminator. In other words, the complete accepted
word is five characters:

```text
h4x0r
```

The terminating null check matters: the program is checking that the input
ends after the `r`, not merely that it begins with `h4x0r`.

## Important check

The input buffer is read with a bounded `%255s` conversion, then the code
checks the constant prefix and the exact terminator position:

```text
input[0..3] == "h4x0"
input[4]    == 'r'
input[5]    == '\0'
```

The last check is what rules out longer strings such as `h4x0r1`.

## Answer

Enter `h4x0r` at the prompt to reach `Good boy!`.

## Running the answer

The isolated run used:

```sh
printf '%s\n' 'h4x0r' | ./good_boy
```

Output:

```text
Enter the password: Good boy!
```

## Tools used

- `strings` — locate the stored prefix and result messages
- `objdump` — inspect the input and byte comparisons
