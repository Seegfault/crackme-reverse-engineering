# crackmepal

Author: Soulaimane FADL  
Summary: Meeting three simple password-format rules

## Overview

This x86-64 Linux crackme takes one command-line argument. It does not check
for one exact password; it validates the argument's length, one character
position, and whether an at-sign appears anywhere.

## Reversing the checks

The program first requires `argc == 2`. It then checks:

1. The password has exactly 9 characters.
2. Character index 4 (the fifth character) is `-`.
3. At least one character is `@`.

There are no other character comparisons in the validation path. This means
many strings satisfy the check.

## Important check

The key branch logic is equivalent to:

```text
require strlen(password) == 9
require password[4] == '-'
require strchr(password, '@') != NULL
```

This explains why the example works without needing to reverse a hidden
constant. The at-sign may appear in any position, including more than once.

## Example answer

```text
@@@@-@@@@
```

This has nine characters, has `-` at index 4, and includes several `@`
characters. The success message is `good job! now keygen me!`.

## Running the example

The isolated run used:

```sh
./crackmeMario '@@@@-@@@@'
```

Output:

```text
good job! now keygen me!
```

## Tools used

- `file` — identify the executable format
- `objdump` — inspect the length, position, and character checks
