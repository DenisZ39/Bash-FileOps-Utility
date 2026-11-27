# FileOps & ProcOps — Multi-Process Linux Indexer

A multi-process Linux filesystem and `/proc` snapshot indexer written in C using POSIX IPC, custom binary snapshot databases, and Bash build/test automation (`fileops.sh`).

## Architecture & Components

The repository is organized across three incremental milestones (`T3/`, `T4/`, `T5/`):

- **T3 — Binary Snapshot Databases & Concurrent Locking (`T3/`):**
  - `fileops_indexer`: Indexes directory trees into a custom `IDX1` binary format storing inode, device, permissions, timestamps, size, and per-file checksums.
  - `proc_snapshot`: Reads Linux `/proc/<pid>/status` and `/proc/<pid>/stat` to snapshot running process memory and CPU ticks (`PRC1`).
  - Uses byte-range POSIX advisory file locks (`fcntl` with `F_SETLKW` / `F_WRLCK`) for safe concurrent updates, plus `db_inspector` and `db_diff` utilities to inspect and diff snapshots.
- **T4 — `mmap` Shared-Memory Manager–Worker Engine (`T4/`):**
  - Manager spawns worker processes via `fork`/`execl` communicating over an `mmap` (`MAP_SHARED`) memory-mapped IPC region.
  - Uses two fixed-capacity circular ring buffers (**128-slot** job queue and **256-slot** results channel) synchronized with inter-process POSIX semaphores (`sem_init(..., 1, ...)`) for producer–consumer backpressure and lock-protected `active_jobs` termination.
- **T5 — Pipe Control Plane & Async-Signal-Safe Shutdown (`T5/`):**
  - Adds a unidirectional non-blocking anonymous pipe (`O_NONBLOCK`, atomic `PIPE_BUF`-bounded `T5MSG` messages) from workers to manager for progress, errors, and exit reporting.
  - Implements async-signal-safe handlers (`volatile sig_atomic_t`) for `SIGINT`, `SIGTERM`, `SIGUSR1` (live status), and `SIGCHLD` (`waitpid` with `WNOHANG` zombie reaping).
  - Supports graceful shutdown with a configurable `--graceful-timeout` and `SIGKILL` fallback, marking interrupted snapshots (`complete=0`) and writing the final binary database atomically via temp-file `rename`.

## Tech Stack

- **Core:** C (GCC `-Wall -Wextra`), Linux
- **POSIX APIs:** `fork`/`execl`, `mmap`, `sem_init`/`sem_wait`/`sem_trywait`, `pipe`, `fcntl` (`O_NONBLOCK`, `F_SETLKW`), POSIX signals, `waitpid`, `/proc`
- **Tooling:** Bash (`tools/fileops.sh` for `init`, `build`, `run`, `clean`, and automated shell test suites)

## Build & Test (Linux)

```bash
git clone https://github.com/DenisZ39/Bash-FileOps-Utility.git
cd Bash-FileOps-Utility/T5
./tools/fileops.sh build
./tools/fileops.sh test
```

## Technical Documentation

- [T3 Binary Database Format & Diff Rules](T3/doc/Format_DB.md)
- [T4 Shared-Memory `mmap` Protocol & Synchronization](T4/doc/MMAP_PROTOCOL.md)
- [T5 Pipe Control Plane & Signal Handling](T5/doc/T5_CONTROL_PLANE.md)
