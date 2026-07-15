# Shell

Custom Unix shell implementation.

## Files

- `src/main.c` -- entry point, sets up signal handlers and runs the REPL loop
- `src/cmd_exec.c` -- top-level command dispatch (built-ins vs external)
- `src/input/` -- prompt display, raw input reading, command parsing (semicolons, pipes, redirection tokens)
- `src/intrinsics/` -- built-in commands: `hop` (cd), `reveal` (ls with colors), `log` (history)
- `src/exotic/` -- job control: `bg`, `fg`, `ping` (send signal), `activities` (list jobs), signal handlers
- `src/redirect/` -- I/O redirection (`<`, `>`, `>>`) and pipe setup
- `src/flow/` -- fork/exec wrappers, job tracking, foreground/background execution
- `include/` -- corresponding header files

## Build

```
make        # builds shell.out
make clean  # removes .o files and binary
```
