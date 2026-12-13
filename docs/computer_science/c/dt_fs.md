# Data Types and Format Specifiers

## Data Types

| Data Type | Typical Size | Range / Precision | Format Specifier |
| --- | --- | --- | --- |
| `char` | 1 byte | -128 to 127 or 0 to 255 (implementation-defined signedness) | `%c` |
| `signed char` | 1 byte | -128 to 127 | `%hhd` / `%hhi` |
| `unsigned char` | 1 byte | 0 to 255 | `%hhu` |
| `short` (`short int`) | 2 bytes | -32,768 to 32,767 | `%hd` / `%hi` |
| `unsigned short` | 2 bytes | 0 to 65,535 | `%hu` |
| `int` | 4 bytes | -2,147,483,648 to 2,147,483,647 | `%d` / `%i` |
| `unsigned int` | 4 bytes | 0 to 4,294,967,295 | `%u` |
| `long` (`long int`) | 4 bytes (Windows) / 8 bytes (Linux, macOS) | -2³¹ to 2³¹ − 1 (4B) / -2⁶³ to 2⁶³ − 1 (8B) | `%ld` / `%li` |
| `unsigned long` | 4 bytes (Windows) / 8 bytes (Linux, macOS) | 0 to 2³² − 1 (4B) / 0 to 2⁶⁴ − 1 (8B) | `%lu` |
| `long long` | 8 bytes | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | `%lld` / `%lli` |
| `unsigned long long` | 8 bytes | 0 to 18,446,744,073,709,551,615 | `%llu` |
| `float` | 4 bytes | ~3.4e-38 to ~3.4e+38 (~6–7 significant digits) | `%f` |
| `double` | 8 bytes | ~1.7e-308 to ~1.7e+308 (~15–16 significant digits) | `%lf` (`scanf`), `%f` (`printf`) |
| `long double` | 8, 12, or 16 bytes (platform-dependent) | Extended precision beyond `double` | `%Lf` |
| `_Bool` / `bool` (`<stdbool.h>`) | 1 byte | `0` (`false`) or `1` (`true`) | `%d` |
| `void` | — | No value / incomplete type | — |

## Format Specifier

C format specifiers control how `printf()` and `scanf()` format input and output.

## Standard Type Specifiers

| Specifier | Data Type | Output / Input Format |
| --- | --- | --- |
| `%d` or `%i` | `int` | Signed decimal integer (`scanf`: `%i` auto-detects base `0x` or `0`) |
| `%u` | `unsigned int` | Unsigned decimal integer |
| `%o` | `unsigned int` | Unsigned octal integer (base 8) |
| `%x` / `%X` | `unsigned int` | Unsigned hexadecimal integer (lowercase `a-f` / uppercase `A-F`) |
| `%f` / `%F` | `double` (`float` in `scanf`) | Decimal floating-point (`%F` capitalizes `INF` and `NAN`) |
| `%e` / `%E` | `double` (`float` in `scanf`) | Scientific notation (lowercase `e` / uppercase `E`) |
| `%g` / `%G` | `double` (`float` in `scanf`) | Shortest representation: chooses `%f` or `%e`/`%E` automatically |
| `%a` / `%A` | `double` (`float` in `scanf`) | Hexadecimal floating-point (C99) |
| `%c` | `char` (promoted to `int` in `printf`) | Single character |
| `%s` | `char *` | Null-terminated string |
| `%p` | `void *` | Memory address / pointer (typically hex) |
| `%n` | `int *` | Writes the number of characters processed so far into the pointer |
| `%%` | None | Prints a literal `%` character |

## Length Modifiers

Place these immediately before the type specifier (e.g., `%ld`, `%llu`, `%lf`) to adjust the expected variable size:

| Modifier | Integer Types (`d`, `i`, `u`, `o`, `x`, `X`) | Floating-Point (`f`, `F`, `e`, `E`, `g`, `G`, `a`, `A`) | Other |
| --- | --- | --- | --- |
| `hh` | `signed char` / `unsigned char` | — | `%hhn` (`signed char *`) |
| `h` | `short` / `unsigned short` | — | `%hn` (`short *`) |
| `l` | `long` / `unsigned long` | `double` (required in `scanf`, ignored in `printf`) | `%lc` (`wint_t`), `%ls` (`wchar_t *`) |
| `ll` | `long long` / `unsigned long long` | — | `%lln` (`long long *`) |
| `L` | — | `long double` | — |
| `z` | `size_t` / `ssize_t` | — | — |
| `t` | `ptrdiff_t` | — | — |
| `j` | `intmax_t` / `uintmax_t` | — | — |

## Common Formatting Flags & Syntax (`printf`)

The full syntax is `%[flags][width][.precision][length]specifier`:

- `-` — Left-align output within the given field width (default is right-aligned).
- `+` — Force a `+` or `-` sign on signed numeric types.
- `(space)` — Prepend a space before positive numbers (ignored if `+` is present).
- `0` — Pad numbers with leading zeros instead of spaces up to the field width.
- `#` — Alternate form: prepends `0` for `%o`, `0x`/`0X` for `%x`/`%X`, and forces a decimal point in floats even with `.0` precision.
- `width` — Minimum number of characters to print (e.g., `%8d`). Use `*` to pass width as an `int` argument.
- `.precision` — Number of digits after the decimal point for floats (e.g., `%.2f`), minimum digits for integers, or maximum characters to print from a string (e.g., `%.5s`).

## Fixed-Width Integer Macros (`<inttypes.h>`)

For exact-width types like `int32_t` or `uint64_t`, C99 provides portable macros concatenated with string literals:

- **Output (`printf`):** `PRId32`, `PRIu64`, `PRIx64` (e.g., `printf("%" PRIu64 "\n", val);`)
- **Input (`scanf`):** `SCNd32`, `SCNu64`, `SCNx64` (e.g., `scanf("%" SCNu64, &val);`)
