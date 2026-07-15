# Reliable UDP File Transfer

Client-server file transfer built on top of UDP with reliability guarantees.

## Files

- `server.c` -- listens for client connections, handles file reception with ACKs
- `client.c` -- reads file and sends it chunk-by-chunk with retransmission on timeout
- `sham.h` / `sham-utils.c` -- shared utilities and protocol definitions (sequence numbers, checksums, packet format)

## How It Works

- Sender breaks the file into fixed-size chunks and assigns sequence numbers
- Receiver sends ACKs for received chunks; sender retransmits on timeout
- Handles packet loss, reordering, and duplicate detection

## Build and Run

```
make
RUDP_LOG=1 ./server 8080
RUDP_LOG=1 ./client 127.0.0.1 8080
```

Set `RUDP_LOG=1` for verbose protocol logging.
