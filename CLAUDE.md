# CLAUDE.md

## Project Overview

Ocelot is a BitTorrent tracker written in C++11 for the [Gazelle](http://whatcd.github.io/Gazelle/) project. It handles announce/scrape requests over TCP and tracks IPv4 peers. Designed for private tracker sites with user authentication, freeleech tokens, and snatching support.

## Build System

GNU Autotools (Automake + Autoconf).

```bash
./configure        # Generate makefiles, detect dependencies
make               # Compile the binary
make install       # Install
```

The binary produced is `ocelot`.

### Compiler Requirements

- GCC/G++ 4.7+ required (4.8.1+ recommended)
- C++11 standard enforced (`-std=c++11`)
- Compiled with `-O2 -march=native -Wall -Wfatal-errors -fstack-protector-strong`

### Dependencies

- **Boost** (1.37+): iostreams, system
- **libev**: Event loop for async I/O
- **MySQL++** (3.2.0+): Database abstraction
- **pthreads**: Threading
- **TCMalloc** (optional, recommended): High-performance memory allocator

Autotools macros for dependency detection are in `m4/`.

## Source Layout

All source files are in the project root (no `src/` directory). The codebase is ~3,200 lines across 22 files (11 `.h` + 11 `.cpp`).

| File | Purpose |
|------|---------|
| `ocelot.h/cpp` | Main entry point, signal handlers, type definitions (peer/torrent/user structs) |
| `config.h/cpp` | INI-style config parser with typed accessors (bool, uint32_t, string) |
| `db.h/cpp` | MySQL abstraction with buffered/batched query system |
| `worker.h/cpp` | Core tracker logic: announce, scrape, peer management |
| `events.h/cpp` | TCP socket handling via libev (`connection_mother` + `connection_middleman`) |
| `schedule.h/cpp` | Periodic maintenance tasks (peer reaping, stats, DB flushes) |
| `site_comm.h/cpp` | HTTP communication with the Gazelle website |
| `user.h/cpp` | User object with upload/download stats |
| `report.h/cpp` | Report endpoint handler |
| `response.h/cpp` | HTTP response formatting |
| `misc_functions.h/cpp` | String utilities, hex encoding/decoding |

## Architecture

Event-driven, multi-threaded design with three layers:

1. **`connection_mother`** - Listens on TCP port (default 34000), accepts connections, spawns middlemen
2. **`connection_middleman`** - Per-client handler; reads requests, passes to worker, writes responses
3. **`worker`** - Pure business logic; no socket I/O; manages torrents, users, peers

### Concurrency

- C++11 `<thread>`, `<mutex>`, `<atomic>` for thread safety
- Lock guards protect critical sections
- Atomic counters for statistics (lock-free)
- Detached threads for reload operations

### Database Buffering

The `db` class queues updates into per-table buffers (users, torrents, peers, snatches) and flushes them in batches on a schedule. This reduces MySQL load significantly. Buffers are mutex-protected.

## Configuration

Runtime config is in `ocelot.conf` (see `ocelot.conf.dist` for template). Key settings:

- `listen_port` (34000) - TCP listen port
- `announce_interval` (1800) - Seconds between client announces
- `peers_timeout` (7200) - Seconds before peers are considered stale
- `readonly` (false) - Run without database writes (for testing)
- MySQL connection details (`mysql_host`, `mysql_username`, `mysql_password`, `mysql_db`)
- `report_password` / `site_password` - 32-char passwords matching Gazelle config

Config is reloadable at runtime via `SIGHUP`.

## Signals

- `SIGHUP` - Reload configuration
- `SIGUSR1` - Reload torrent list, user list, client whitelist from DB
- `SIGINT/SIGTERM` - Graceful shutdown

## Command-Line Options

- `-c <path>` - Config file path (defaults to `./ocelot.conf`)
- `-v` - Verbose mode (print flush status)

## Required Database Tables

Must exist in the configured MySQL database (schema from Gazelle):
`torrents`, `users_freeleeches`, `users_main`, `xbt_client_whitelist`, `xbt_files_users`, `xbt_snatched`

## Testing

No automated test suite exists. Testing is done via manual integration testing against a running Gazelle instance. The `readonly = true` config option allows running without database writes for safe testing.

## Code Conventions

- C++11 standard; no newer standards used
- Snake_case for variables and functions
- Structs for data objects (`torrent`, `peer`, `user`)
- `std::unordered_map` for primary data containers (torrents, users)
- Header guards use `#ifndef CLASSNAME__H` pattern
- No external formatting tools configured; maintain consistency with existing style
- Prefer STL containers and algorithms
- Use `std::lock_guard<std::mutex>` for mutex locking
- Use `std::atomic` for counters/stats that don't need full mutex protection

## Key Files for Common Tasks

- **Adding a new tracker endpoint**: `worker.h/cpp` (request handling), `events.cpp` (routing)
- **Changing database schema/queries**: `db.h/cpp`
- **Modifying peer tracking logic**: `worker.cpp` (announce handler)
- **Adding configuration options**: `config.cpp` (add default), `ocelot.conf.dist` (document)
- **Changing network behavior**: `events.h/cpp`
- **Modifying scheduled tasks**: `schedule.h/cpp`
