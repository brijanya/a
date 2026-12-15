# Important functions in the <ctype.h\>

`<ctype.h>` in C provides **character** classification and case-conversion functions rather than whole-string functions, though you frequently call them inside a loop to inspect or transform each character of a string.

### Character Classification Functions

Each function takes an `int` argument—normally an `unsigned char` value or `EOF`—and returns a non-zero value (true) if the character matches the category, or `0` (false) otherwise:

| Function | Checks Whether Character Is... | Typical String Use |
| --- | --- | --- |
| `isalpha(c)` | An alphabetic letter (`A`–`Z` or `a`–`z` in the C locale) | Checking if a word or identifier contains only letters |
| `isdigit(c)` | A decimal digit (`0`–`9`) | Checking if input or a token consists of digits |
| `isalnum(c)` | Alphanumeric (`isalpha(c)` or `isdigit(c)`) | Validating usernames, slugs, or alphanumeric codes |
| `isspace(c)` | Whitespace (space, `\t`, `\n`, `\r`, `\v`, `\f`) | Trimming leading or trailing spaces in a string |
| `isupper(c)` | An uppercase letter (`A`–`Z`) | Counting uppercase letters or checking acronym format |
| `islower(c)` | A lowercase letter (`a`–`z`) | Checking case in passwords or text filters |
| `ispunct(c)` | A punctuation character (printable, not space or alphanumeric) | Stripping punctuation marks from words |
| `isxdigit(c)` | A hexadecimal digit (`0`–`9`, `a`–`f`, `A`–`F`) | Validating hex color codes or memory addresses |
| `iscntrl(c)` | A control character (such as `\n`, `\t`, or ASCII codes `0`–`31` and `127`) | Filtering non-printable control bytes from text |
| `isprint(c)` | A printable character including space | Checking if characters can be displayed cleanly |
| `isgraph(c)` | A printable character **excluding** space | Checking for visible non-space characters |

### Case Conversion Functions

* **`tolower(c)`:** Converts an uppercase letter to lowercase and returns it as an `int`; returns `c` unchanged if it is not uppercase.
* **`toupper(c)`:** Converts a lowercase letter to uppercase and returns it as an `int`; returns `c` unchanged if it is not lowercase.

### Important Pitfall When Using `<ctype.h>` on Strings

Always cast a `char` to `unsigned char` before passing it to `<ctype.h>` functions—for example, `tolower((unsigned char)str[i])`. If `char` is signed on your platform and a character has a negative value (such as extended ASCII or UTF-8 bytes), passing a plain `char` directly can cause **undefined behavior**.