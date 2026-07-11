*This project has been created as part of the 42 curriculum by tmase, gimaie.*

## Description
Minishell is a lightweight implementation of a Bash-like shell written in C. The primary goal is to master process creation (`fork`), coordination (`wait`, `waitpid`), and advanced file descriptor manipulation (pipes and redirections).

### Core Features
- **Prompt & History:** Displays a shell prompt and tracks command history via readline.
- **Execution:** Resolves and runs executables using absolute, relative, or `PATH`-based tracks.
- **Signals:** Implements standard Bash handling for `ctrl-C`, `ctrl-D`, and `ctrl-\`.
- **Quotes & Parsing:** Handles single quotes `'` and double quotes `"` (with `$` expansion).
- **Redirections:** Supports input (`<`), output (`>`), append (`>>`), and heredoc (`<<`) modes.
- **Pipes:** Multi-command pipelines connected sequentially via `|`.
- **Built-ins:** Fully implements `echo -n`, `cd`, `pwd`, `export`, `unset`, `env`, and `exit`.

## Resources

### Documentation
- [GNU Readline Library](https://tiswww.case.edu/php/chet/readline/rltop.html)
- [POSIX Shell Command Language Specifications](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html)
- [Linux Programmer's Manual](https://man7.org/linux/man-pages/) (for system calls like `execve`, `dup2`, `pipe`)

### AI Usage Statement
AI tools were selectively used to streamline development workflow and prevent redundant tasks:
- **Tokenization & Parsing:** Assisted in conceptualizing the abstract syntax tree (AST) architecture and token isolation constraints.
- **Debugging:** Used to identify potential race conditions, deadlocks in pipe piping, and memory management leaks.
- **Testing:** Helped design automated script sequences to test bash edge cases against minishell output.

*Every block of AI-generated code or architecture layout was thoroughly analyzed, refactored, and verified with peers to guarantee a full understanding of the underlying logic.*


## Instructions

### Compilation
The program compiles using `cc` with `-Wall -Wextra -Werror` flags. Use the following rules:
- `make` - Compiles the `minishell` executable.
- `make clean` - Removes object files.
- `make fclean` - Removes object files and the binary executable.
- `make re` - Forces a complete re-compilation.

### Execution
Run the compiled shell directly from your terminal:
```bash
make && ./minishell
