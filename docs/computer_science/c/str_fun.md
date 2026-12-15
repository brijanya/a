# Important functions in the <string.h\>

The `<string.h>` header in C provides functions for measuring, copying, joining, comparing, searching, and tokenizing null-terminated strings, as well as manipulating raw memory blocks.

### Core String Functions

| Function | Purpose | Key Detail |
| --- | --- | --- |
| `strlen(s)` | Returns string length | Counts characters before `'\0'`; does **not** include `'\0'`. |
| `strcpy(dest, src)` | Copies a string | Copies `src` including `'\0'` into `dest`; `dest` must be large enough to avoid buffer overflow. |
| `strncpy(dest, src, n)` | Copies up to `n` characters | Pads with `'\0'` if `src` is shorter than `n`, and may **not** null-terminate if `src` has at least `n` characters. |
| `strcat(dest, src)` | Appends `src` to `dest` | Starts at `dest`'s existing `'\0'` and writes a new `'\0'` at the end; `dest` needs enough room for both strings plus `'\0'`. |
| `strncat(dest, src, n)` | Appends at most `n` characters | Copies up to `n` characters from `src` to `dest` and always appends a terminating `'\0'`. |
| `strcmp(s1, s2)` | Compares two strings | Returns `0` if equal, `< 0` if `s1` comes before `s2`, and `> 0` if `s1` comes after `s2`. |
| `strncmp(s1, s2, n)` | Compares up to `n` characters | Same return convention as `strcmp`, stopping after `n` characters or at `'\0'`. |

### Searching & Tokenizing Strings

* **`strchr(s, c)`:** Finds the **first** occurrence of character `c` in string `s` and returns a pointer to it (or `NULL` if not found).
* **`strrchr(s, c)`:** Finds the **last** occurrence of character `c` in string `s` and returns a pointer to it (or `NULL` if not found).
* **`strstr(haystack, needle)`:** Finds the **first** occurrence of substring `needle` inside `haystack` and returns a pointer to its start (or `NULL` if not found).
* **`strtok(str, delim)`:** Splits a string into tokens separated by any delimiter character in `delim`; **modifies** the string by inserting `'\0'` characters.
* **`strspn(s, accept)` / `strcspn(s, reject)`:** Returns the length of the initial segment of `s` made up entirely of characters in `accept` (`strspn`) or none of the characters in `reject` (`strcspn`).

### Raw Memory Functions in `<string.h>`

Because C strings are just byte sequences, `<string.h>` also includes general memory functions that work on any data type:

* **`memcpy(dest, src, n)`:** Copies `n` bytes from `src` to `dest` (source and destination regions must **not** overlap).
* **`memmove(dest, src, n)`:** Copies `n` bytes safely even when `src` and `dest` **overlap**.
* **`memset(dest, c, n)`:** Fills `n` bytes of `dest` with byte value `(unsigned char)c`.
* **`memcmp(s1, s2, n)`:** Compares the first `n` bytes of two memory blocks.

*(Note: Common helpers you might see in tutorials like `strrev` are not part of standard ISO C `<string.h>`.)*