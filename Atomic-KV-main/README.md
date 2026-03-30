# Atomic-KV

Atomic-KV is a Redis-inspired, in-memory key-value store written in C with a multithreaded TCP server and custom core data structures.

This project was built collaboratively by:
- WuXin (GitHub: https://github.com/apuravmanhas)
- Mithun (GitHub: https://github.com/monster239m)

## Why this project is cool

Atomic-KV is not just a toy command parser. It combines systems programming + data structure engineering in one place:
- Thread-safe in-memory storage
- TCP server + CLI client
- Skip list, hash map, radix tree, and ring buffer implementations
- Stress-test friendly workflow

If you want to understand how Redis-like internals feel in C, this is a strong practical base.

## Features

- Multithreaded key-value server
- Interactive CLI client
- Redis-like command set
- Prefix and range query support
- Dedicated tests for core structures + stress testing

## Tech Stack

- Language: C (C11)
- Networking: Winsock2
- Build: GNU Make + GCC
- Platform target: Windows/MinGW-style toolchain

## Project Structure

```
Atomic-KV-main/
|-- src/
|   |-- main.c
|   |-- server.c
|   |-- command.c
|   |-- skiplist.c
|   |-- hashmap.c
|   |-- radix_tree.c
|   `-- ring_buffer.c
|-- include/
|   |-- common.h
|   |-- server.h
|   |-- command.h
|   |-- skiplist.h
|   |-- hashmap.h
|   |-- radix_tree.h
|   `-- ring_buffer.h
|-- client/
|   `-- cli.c
|-- tests/
|   |-- test_skiplist.c
|   |-- test_hashmap.c
|   |-- test_radix.c
|   |-- test_ring_buffer.c
|   `-- test_stress.c
|-- Makefile
|-- PROJECT_REPORT.md
`-- README.md
```

## Build

Requirements:
- GCC (C11 compatible)
- GNU Make
- Windows environment with Winsock support (for current build setup)

Commands:

```bash
# Build server + client
make all

# Build only server
make server

# Build only client
make client

# Run all tests
make tests

# Clean artifacts
make clean
```

## Run

Start server:

```bash
./redis-clone.exe
```

Default server port is `6380`.

Start CLI (connects to 127.0.0.1:6380 by default):

```bash
./client.exe
```

CLI usage examples:

```text
SET user:1 Apurav
GET user:1
DEL user:1
PING
INFO
KEYS user:*
RANGE a z
QUIT
```

## Supported Commands

- `SET key value`
- `GET key`
- `DEL key`
- `KEYS prefix*`
- `RANGE start_key end_key`
- `PING`
- `INFO`
- `QUIT` / `EXIT`

CLI built-in helper commands:
- `help`
- `BENCH n threads`

## Testing

Run individual tests:

```bash
make test_skiplist
make test_hashmap
make test_radix
make test_ring_buffer
make test_stress
```

## Architecture Snapshot

- Hash map is the primary key-value store.
- Skip lists are used in hash buckets for ordered chains.
- Radix tree supports prefix searches (`KEYS`) and complements lookup operations.
- Ring buffer module is implemented and tested for circular queue workloads.

## Known Notes

- Current build scripts are Windows-oriented (`.exe` targets and Winsock linking).
- Linux portability is possible, but socket/thread compatibility adjustments would be required.

## Roadmap Ideas

- Persistence (RDB/AOF style)
- Additional Redis-like data types
- Better protocol compatibility
- More integration tests and benchmark dashboards

## Documentation

For the detailed academic and implementation write-up, see [PROJECT_REPORT.md](PROJECT_REPORT.md).
