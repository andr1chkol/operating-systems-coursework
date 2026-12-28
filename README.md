# Operating Systems Coursework — xv6

Laboratory assignments from the Operating Systems course at FEI STU. This repository is based on the RISC-V version of MIT's xv6 teaching operating system.

The coursework is organized into separate Git branches, each based on the corresponding lab. The original xv6 documentation is retained in [README](README).

## Lab branches

| Branch | Coursework topics |
| --- | --- |
| [util](https://github.com/andr1chkol/operating-systems-coursework/tree/util) | User-space utilities: sleep, sixfive and memory dump |
| [syscall](https://github.com/andr1chkol/operating-systems-coursework/tree/syscall) | System calls and sandbox-related exercises |
| [pgtbl](https://github.com/andr1chkol/operating-systems-coursework/tree/pgtbl) | Page tables, page access tracking and superpages |
| [traps](https://github.com/andr1chkol/operating-systems-coursework/tree/traps) | Backtrace and alarm handling |
| [cow](https://github.com/andr1chkol/operating-systems-coursework/tree/cow) | Copy-on-write fork |
| [lock](https://github.com/andr1chkol/operating-systems-coursework/tree/lock) | Per-CPU allocation and read-write spinlocks |
| [fs](https://github.com/andr1chkol/operating-systems-coursework/tree/fs) | Large files and symbolic links |
| [mmap](https://github.com/andr1chkol/operating-systems-coursework/tree/mmap) | Memory-mapping lab |

## Running xv6

The original xv6 README describes the required RISC-V GNU toolchain and QEMU emulator.

```bash
git clone https://github.com/andr1chkol/operating-systems-coursework.git
cd operating-systems-coursework
git switch util
make qemu
```

Select the branch corresponding to the lab you want to explore. The repository includes lab-specific configuration and grading utilities.

## Attribution

xv6 is an educational operating system developed at MIT. This repository contains course work on top of that existing codebase. See the [original documentation](README), [license](LICENSE), and [MIT course site](https://pdos.csail.mit.edu/6.1810/) for details and upstream acknowledgments.
