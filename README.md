# XJTU-OS-LAB

XJTU-OS-LAB: Autumn 2024 Operating System Lab

## Contents

| Folder | Topic |
|---|---|
| `LAB1` | Processes, threads and spinlocks |
| `LAB2` | Signals, pipes, and memory allocation and paging |
| `LAB3` | An EXT2-like file system |
| `Experiment Report` | Full report (Chinese) |

## Build

On Linux with GCC:

```bash
gcc -pthread LAB1/1_spinlock.c -o spinlock && ./spinlock
```

`1_system.c` and `1_thread_sys_exe.c` run a helper program named `called` from the current directory. Build it first:

```bash
gcc LAB1/1_called.c -o called
```
