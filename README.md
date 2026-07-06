# C Shell

A custom Unix shell written in C with support for job control, I/O redirection, piping, signal handling, and background processes. Also includes a reliable UDP file transfer client/server and xv6 scheduler modifications.

## Shell Features

- **Built-in commands**: `hop` (cd), `reveal` (ls), `log` (history), `activities` (list background jobs)
- **Job control**: `bg` / `fg` to move processes between foreground and background
- **I/O redirection**: Input (`<`) and output (`>`, `>>`) redirection
- **Pipes**: Multi-stage pipelines with `|`
- **Signal handling**: `ping` command to send signals, Ctrl+C / Ctrl+Z handling
- **Background execution**: Run commands with `&`
- **Command parsing**: Semicolon-separated commands, whitespace handling

## Networking — Reliable UDP File Transfer

A client-server file transfer system built on UDP with reliability guarantees (retransmission, ordering, loss detection).

```bash
cd networking
make
RUDP_LOG=1 ./server 8080
RUDP_LOG=1 ./client 127.0.0.1 8080
```

## xv6 Scheduler Modifications

Modified xv6-riscv to implement and compare scheduling policies:
- **Round Robin** (default)
- **First Come First Serve (FCFS)**
- **Completely Fair Scheduler (CFS)** with virtual runtime tracking

See [xv6/report.md](xv6/report.md) for benchmark results and analysis.

## Build & Run

```bash
cd shell
make
./shell.out
```

## Project Structure

```
shell/
  src/           — Shell source code
    input/       — Input handling, parsing, prompt display
    intrinsics/  — Built-in commands (hop, log, reveal)
    exotic/      — Job control (bg, fg, ping, signals, activities)
    redirect/    — I/O redirection and pipes
    flow/        — Job/process execution management
  include/       — Header files (mirroring src/ structure)
networking/      — Reliable UDP client/server
xv6/             — Scheduler patches and benchmark report
```
