# User Programs

atlOS runs small C programs from its disk in **ring 3**, each in an address
space of its own. A program talks to the kernel through `int $0x80` system
calls (`write`, `exit` so far); when it faults, only the program ends.

```
atlOS:/> run /disk0/BIN/COUNT.ELF
started pid 1
atlOS:/> 1 2 3 4 5
[pid 1 COUNT.ELF exited with 15]
```

- **Writing a program**: [user/README.md](https://github.com/oguzhankynk/atlOS/blob/development/user/README.md)
  — the environment (no libc, no floating point), memory layout, system
  calls, exit codes, a first program step by step, debugging a crash with
  `scripts/symbolize.sh`.
- **How the kernel does it**: [kernel/proc/README.md](https://github.com/oguzhankynk/atlOS/blob/development/kernel/proc/README.md)
  — ELF loading, entering ring 3 with `iretq`, `TSS.rsp0`, user pointer
  checks, ending a program.

Programs are cooperative like everything else: one that never exits keeps
the CPU.
