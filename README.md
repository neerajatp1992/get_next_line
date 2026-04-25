*This project has been created as part of the 42 curriculum by netheloo.*

---

## Description

The purpose of this project is to implement a function that reads a file descriptor line by line.

Each call to `get_next_line` returns the next line from a file, including the newline character (`\n`) if it exists.

The function must be able to:

* Handle continuous reading from a file
* Preserve unread data between function calls
* Work with different buffer sizes defined at compile time

The goal of this project is to understand:

* Static variables
* Dynamic memory allocation
* File descriptor handling
* Buffered reading

---

## Instructions

### Compilation

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c
```

Optional buffer size definition:

```bash
cc -D BUFFER_SIZE=42 ...
```

---
### ▶️ Execution Example

```c
int fd = open("file.txt", O_RDONLY);
char *line;

while ((line = get_next_line(fd)) != NULL)
{
    printf("%s", line);
    free(line);
}
close(fd);
```

---
## 🧠 Algorithm Explanation & Justification

### 🔹 Algorithm Used: Buffered Incremental Reading

This project uses a buffered reading approach with a static memory buffer.

### 🔁 How it works

1. Read data from file using `read()` into a temporary buffer
2. Append data to a static storage (`temp_mem`)
3. Continue until a newline (`\n`) or EOF is found
4. Extract one complete line
5. Store remaining data for the next call

### 📌 Why this approach is used

* Reduces number of system calls
* Efficient for large files
* Handles unknown file sizes
* Preserves state between function calls

## Resources

### References

* (https://www.w3schools.com/c/)
* Linux `read` system call manual
* POSIX file descriptor documentation
* 42 subject PDF for get_next_line
* (https://www.geeksforgeeks.org/c/)


### AI Usage

During the developmentof this project,AI tools were used as a learning aid only.
specically:

* Clarify edge cases
* Improve understanding of static variables


