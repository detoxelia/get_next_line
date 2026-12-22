*This project has been created as part of the 42 curriculum by elistrud.*

# get_next_line

## Description

**get_next_line** is a C function that returns the next line of a file, one call at a time, from a file descriptor.

```c
char *get_next_line(int fd);
```

**Goal.** Learn to read from a file descriptor in a controlled way, and to handle two core C topics: **static variables** (state that survives between calls) and **dynamic memory management** (no leaks, no double frees, correct behavior on every error path).

**Overview.**

- Each call returns the next line, **including the trailing `\n`** when there is one.
- It returns `NULL` when there is nothing left to read (EOF) or when an error occurs (invalid `fd`, `BUFFER_SIZE <= 0`, `read` failure, `malloc` failure).
- The last line of a file is returned without `\n` if the file doesn't end with one.
- It works on files, standard input, and any other readable file descriptor.
- The read size is set at compile time with `-D BUFFER_SIZE=n`. The code behaves identically for any positive value, from `1` to very large ones.
- Only `read`, `malloc` and `free` are used.

**Files.**

| File | Content |
|---|---|
| `get_next_line.h` | Prototypes and the default `BUFFER_SIZE` (42) |
| `get_next_line.c` | `get_next_line` and the static helper `ft_read_file` |
| `get_next_line_utils.c` | `ft_strlen_gnl`, `ft_strjoin_gnl`, `ft_strchr_gnl`, `ft_extract_line`, `ft_update_stash` |

> This version covers the mandatory part: it keeps a single static stash, so it is meant to read one file descriptor at a time.

## Instructions

### Compilation

The files are compiled together with your own `main.c`. The buffer size is defined at compile time:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
```

If `-D BUFFER_SIZE` is omitted, the default value of `42` from `get_next_line.h` is used.

### Usage example

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include "get_next_line.h"

int main(int argc, char **argv)
{
    int     fd;
    char    *line;

    if (argc != 2)
        return (1);
    fd = open(argv[1], O_RDONLY);
    if (fd < 0)
        return (1);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

```bash
./gnl file.txt
```

The caller is responsible for freeing every returned line.

### Testing

Try several buffer sizes, including extreme ones, and check for leaks:

```bash
for n in 1 2 42 9999 10000000; do
    cc -Wall -Wextra -Werror -D BUFFER_SIZE=$n get_next_line.c get_next_line_utils.c main.c -o gnl
    valgrind --leak-check=full --error-exitcode=1 ./gnl file.txt > /dev/null
done
```

Cases worth testing: empty file, file with a single `\n`, file without a final newline, very long line, invalid fd (`-1`), standard input (`./gnl /dev/stdin`).

## Algorithm

### Principle

The function keeps a **static string, the "stash"**, which holds everything that has been read from the file descriptor but not yet returned to the caller. Each call goes through three steps:

1. **Read** (`ft_read_file`): while the stash contains no `\n` and the end of the file hasn't been reached, call `read(fd, buffer, BUFFER_SIZE)` and append the result to the stash (`ft_strjoin_gnl`).
2. **Extract** (`ft_extract_line`): copy from the start of the stash up to and including the first `\n` (or to the end of the stash if there is none) into a newly allocated string. This is the returned line.
3. **Update** (`ft_update_stash`): allocate a new stash containing only what comes after the extracted line, and free the old one. If nothing remains, the stash is freed and set to `NULL`.

```
file:   "hello\nworld\nbye"        BUFFER_SIZE = 4

call 1: read "hell" -> read "o\nwo"   stash = "hello\nwo"   (contains \n, stop reading)
        line  = "hello\n"
        stash = "wo"

call 2: stash has no \n -> read "rld\n"  stash = "world\n"
        line  = "world\n"
        stash = NULL  (nothing left)

call 3: read "bye"   -> read EOF (0)    stash = "bye"
        line  = "bye"
        stash = NULL

call 4: stash is NULL, read returns 0   -> returns NULL
```

### Why this algorithm

- **A static stash is the simplest correct way to keep state.** `read` consumes data from the file descriptor and cannot be "un-read". Whatever was read past the end of the current line must be kept somewhere between two calls. A static variable is the only mechanism allowed for that, and a single string keeps the logic easy to reason about.
- **Reading until a `\n` is found makes it independent of `BUFFER_SIZE`.** A line may be shorter than the buffer (several lines arrive in one `read`, so the remainder is kept in the stash) or much longer than the buffer (several `read` calls are needed). The loop condition `!ft_strchr_gnl(stash, '\n') && bytes > 0` handles both cases with the same code. It also avoids reading more than necessary: it stops as soon as a full line is available.
- **Separating read / extract / update keeps each function small and testable**, which fits the 42 Norm constraints (function length, number of functions per file) and makes error handling explicit: each step either succeeds or frees what it owns and returns `NULL`.
- **Memory safety on every path.** The temporary buffer is always freed. On a `read` error, the buffer and the stash are freed. If `ft_strjoin_gnl` fails, it frees the old stash itself. The stash is reset to `NULL` whenever it is emptied, so the next call starts from a clean state and no memory is left allocated after EOF.
- **`BUFFER_SIZE + 1` allocation** leaves room for the `'\0'` terminator, so the buffer can safely be treated as a C string after each `read`.

### Complexity and trade-offs

- Each call costs time proportional to the data it handles: reading and joining, copying the line, and copying the remainder into the new stash.
- Joining creates a new string at every `read`, so a very long line read with a very small `BUFFER_SIZE` costs roughly `O(L² / BUFFER_SIZE)` for a line of length `L`. In exchange, the code stays simple and has few places where memory can leak.
- Alternatives considered: a linked list of buffers (avoids re-copying but needs more code and more allocations to manage), or a `realloc`-style doubling strategy (not available here, since only `malloc` and `free` are allowed). The "stash + join" approach is the best compromise between correctness, readability and the project's constraints.
- Limitation: since there is a single static stash, alternating calls on different file descriptors would mix their data. Supporting several descriptors at once is what the bonus part addresses (one stash per `fd`).

## Resources

### References

- `man 2 read`, `man 3 malloc`, `man 3 free`: behavior of the system call and of the allocation functions used by the project.
- *The C Programming Language*, Brian W. Kernighan and Dennis M. Ritchie: chapter on storage classes (static variables) and on strings.
- Beej's Guide to C Programming: free online guide covering pointers, strings and dynamic memory.
- Valgrind documentation (Memcheck): detecting memory leaks and invalid accesses.
- Wikipedia, "File descriptor" and "Static variable": background on the concepts used by the project.
- The 42 Norm and the get_next_line subject (version 14.3).

### Use of AI

> **To adjust before submitting:** describe honestly how you used AI, task by task. The subject asks for exactly which tasks and which parts of the project. The lines below are a template.

- **README:** the structure and a first draft of this README were generated with an AI assistant (Claude) from the project's source code and the README requirements of the subject. I then reviewed and corrected it.
