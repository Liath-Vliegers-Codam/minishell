*This project has been created as part of the 42 curriculum by livliege and eandela.*

# minishell

![score](https://img.shields.io/badge/score-101%2F100-brightgreen)

Our own small Unix shell, written in C and modelled on bash: a prompt with history, pipes, redirections, here-documents, environment variables, quotes, signals and seven built-in commands.

## Description

minishell reads a command line, splits it into tokens, expands variables and quotes, builds a list of commands and runs them, connected with pipes and redirections where needed. It behaves like bash for everything the subject asks for:

- a **prompt** with a working **history** (GNU readline);
- running programs through `PATH`, or with a relative or absolute path;
- **quotes:** `'single quotes'` stop all interpretation, `"double quotes"` stop everything except `$`;
- **redirections:** `<` input, `>` output, `>>` append, `<<` here-document;
- **pipes:** `cmd1 | cmd2 | cmd3`;
- **environment variables:** `$VAR` and `$?` (the exit status of the last command);
- **signals:** `ctrl-C` shows a new prompt, `ctrl-D` exits the shell, and `ctrl-\` does nothing, like in bash;
- **built-ins:** `echo` (with `-n`), `cd`, `pwd`, `export`, `unset`, `env` and `exit`.

`SHLVL` is also updated when minishell is started inside itself.

The bonus part (`&&`, `||`, parentheses and `*` wildcards) was not done.

## Instructions

minishell needs the GNU readline library:

```sh
# Debian / Ubuntu
sudo apt install build-essential libreadline-dev
```

```sh
make            # builds libft and minishell
make clean      # removes object files
make fclean     # also removes the executable
make re         # fclean + all

./minishell
```

Some examples:

```sh
echo "Hello $USER" | tr a-z A-Z
ls -la | grep minishell | wc -l
< Makefile grep NAME > result.txt
cat << EOF
here-document input
EOF
export GREETING='hi there'
echo $GREETING
notacommand
echo $?          # 127
```

## How it works

A command line goes through four stages:

1. **Tokenizer** (`src/tokenizer/`): splits the input into tokens: words, pipes (`|`) and redirection operators (`<`, `>`, `>>`, `<<`). Quoted parts stay together as one word, and unclosed quotes are reported as an error.
2. **Expander** (`src/expander/`): replaces `$VAR` and `$?` with their values (not inside single quotes), then removes the quotes.
3. **Parser** (`src/parser/`): turns the tokens into a list of commands. Each command has its arguments and its redirections, and syntax errors like `| echo hi` are caught here.
4. **Executor** (`src/executor/`):
   - a single built-in like `cd` or `export` runs in the shell process itself, so it can change the shell's state;
   - everything else runs in a child process (`fork` + `execve`), with a `pipe` between each pair of commands and `dup2` for the redirections;
   - here-documents are read before the commands start;
   - the shell waits for all children and saves the exit status of the last one in `$?`.

Other parts:
- **Environment** (`src/environment_list/`): the environment is stored as a linked list, so `export` and `unset` can change it. It is converted back to a `char **` for `execve`.
- **Signals** (`src/signals/`): different signal handlers for the prompt, for running commands and for here-documents, using one global variable to store the received signal (the only global the subject allows).
- **Errors and cleanup** (`src/errors_and_exit/`): error messages like bash, exit codes (127 for "command not found", 2 for syntax errors) and freeing everything on exit.

## What I learned

- **How a shell works:** reading input, tokenizing, expanding, parsing and executing are separate steps, and every step has its own edge cases.
- **Processes and pipes on a larger scale:** many commands connected with pipes, closing every unused file descriptor, and collecting the right exit status.
- **Parsing:** handling quotes, variables and syntax errors without a parser library.
- **Signals:** how `ctrl-C`, `ctrl-D` and `ctrl-\` behave in different situations (prompt, running program, here-doc).
- **Working in a team:** dividing the work, agreeing on the data structures that connect the parts, and using git together.
- **Testing:** comparing every case with bash, and checking for leaks and open file descriptors with valgrind.

## Resources

- [Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html), especially [shell operation](https://www.gnu.org/software/bash/manual/html_node/Shell-Operation.html), [quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html) and [redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
- [GNU Readline library](https://tiswww.case.edu/php/chet/readline/rltop.html)
- Man pages: [`fork(2)`](https://man7.org/linux/man-pages/man2/fork.2.html), [`execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html), [`pipe(2)`](https://man7.org/linux/man-pages/man2/pipe.2.html), [`dup2(2)`](https://man7.org/linux/man-pages/man2/dup.2.html), [`signal(7)`](https://man7.org/linux/man-pages/man7/signal.7.html), [`sigaction(2)`](https://man7.org/linux/man-pages/man2/sigaction.2.html)
- [Writing your own shell (Stephen Brennan)](https://brennan.io/2015/01/16/write-a-shell-in-c/)
- [CodeVault on YouTube](https://www.youtube.com/@CodeVault): processes, pipes and signals in C

**AI usage:** this README was written with help from Claude (AI) after the project was finished.
