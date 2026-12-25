# sysmgr-c

`sysmgr-c` is a Linux system manager written in procedural C11. It reads live
kernel state from `/proc` and Linux system calls, and provides process and host
diagnostics. Process signaling and priority changes are available as explicit,
guarded write operations.

The program reads kernel interfaces directly; it does not shell out to tools
such as `ps`, `top`, or `systemctl`. The project has no third-party runtime
dependencies.

## Build and install

Requirements: Linux, a C11 compiler such as GCC, libc, and GNU Make.

```sh
make
make check
make install
```

The default build uses `gcc -std=c11 -O2 -Wall -Wextra -D_GNU_SOURCE`. The
binary is built as `bin/sysmgr-c`. Installation places it at
`~/.local/bin/sysmgr-c`; set `PREFIX` to change the install prefix.

Run it from the build directory:

```sh
./bin/sysmgr-c help
./bin/sysmgr-c info
./bin/sysmgr-c ps
```

## Commands

| Command | Description |
| --- | --- |
| `sysmgr-c info` | Host and kernel details, CPU count, uptime, load, run queue, memory, and OOM counter |
| `sysmgr-c mem` | Memory, swap, swappiness, and overcommit information |
| `sysmgr-c fs` | Mounted filesystem capacity, usage, and inode usage |
| `sysmgr-c ps [--all] [--sort=cpu\|mem\|pid] [--filter=NAME] [--state=R\|S\|D\|Z]` | Process list with optional filtering and sorting |
| `sysmgr-c show <pid>` | Details for a process, including status, command line, OOM score, and file descriptors |
| `sysmgr-c monitor [--interval N]` | Repeated text refresh; displays three samples when output is piped |
| `sysmgr-c audit [--watch N]` | Run 13 kernel-state checks; exits with status 1 if a check fails |
| `sysmgr-c deadlock [--demo] [--scan] [--request 'P0 1,0,2']` | Banker's-algorithm demonstration/request trial and live wait scan |
| `sysmgr-c signal <pid> <TERM\|KILL\|STOP\|CONT\|HUP\|INT\|USR1> --confirm` | Send a signal to a process |
| `sysmgr-c renice <pid> <nice> --confirm` | Change a process's nice value |
| `sysmgr-c version` / `sysmgr-c help` | Print version or usage information |

Exit statuses are `0` for success, `1` for an operation failure (including an
audit failure), and `2` for invalid usage or an action refused by a safety
guard.

## Safety

Most commands only inspect kernel state. `signal` and `renice` change live
process state and require the explicit `--confirm` option. Without it, the
program prints the command to rerun and exits without performing the action.

The program refuses to signal PID 1 and refuses to signal itself, except that
`SIGCONT` is allowed for its own process. Process state and permissions can
change between inspection and an action; use the write commands only when you
understand their effect. Changing nice to a lower value may require
`CAP_SYS_NICE`; the kernel can reject unauthorized operations with `EPERM`.

## Data sources

The program reads Linux interfaces including `/proc/stat`,
`/proc/<pid>/stat`, `/proc/<pid>/status`, `/proc/meminfo`, `/proc/vmstat`,
`/proc/loadavg`, `/proc/uptime`, and `/proc/mounts`. It also uses `uname(2)`,
`statvfs(2)`, and `sysconf(3)`. Process-state labels follow the kernel state
characters, including running (`R`), sleeping (`S`), uninterruptible sleep
(`D`), stopped (`T`/`t`), zombie (`Z`), and idle (`I`).

## Limitations

- Linux only; `/proc` must be mounted.
- In containers, `/proc/locks` may be empty or masked, so the lock scan may not
  have complete information.
- Operations requiring privileges (for example, changing another user's
  process priority) may fail with a permission error.
- `monitor` is an ANSI text refresh, not a full-screen curses interface.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
