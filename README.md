# C Shell

Custom Unix shell written in C with job control, I/O redirection, piping, signal handling, and background processes. Also includes a reliable UDP file transfer system and xv6 scheduler modifications.

## Shell Features

- Built-in commands: `hop` (cd), `reveal` (ls), `log` (history), `activities` (list bg jobs)
- Job control: `bg` / `fg` to move processes between foreground and background
- I/O redirection: `<`, `>`, `>>`
- Multi-stage pipes with `|`
- Signal handling: `ping` command to send signals, Ctrl+C / Ctrl+Z handling
- Background execution with `&`
- Semicolon-separated commands

## Build and Run

```
cd shell
make
./shell.out
```

## Networking -- Reliable UDP File Transfer

Client-server file transfer on top of UDP with retransmission, ordering, and loss detection.

```
cd networking
make
./server 8080
./client 127.0.0.1 8080
```

## xv6 Scheduler Modifications

Modified xv6-riscv to implement and compare scheduling policies:
- Round Robin (default)
- First Come First Serve (FCFS)
- Completely Fair Scheduler (CFS) with virtual runtime tracking

See `xv6/report.md` for benchmark results.

## Project Structure

```
shell/
  src/           -- shell source code
    input/       -- input handling, parsing, prompt display
    intrinsics/  -- built-in commands (hop, log, reveal)
    exotic/      -- job control (bg, fg, ping, signals, activities)
    redirect/    -- I/O redirection and pipes
    flow/        -- job/process execution management
  include/       -- header files (mirrors src/ layout)
networking/      -- reliable UDP client/server
xv6/             -- scheduler patches and benchmark report
```
