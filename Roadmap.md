# Roadmap

Known gaps and likely next steps; nothing here is scheduled.

**In the tree, not wired up**
- ATA disk driver, FAT16 and the VFS (the device manager does not detect disks yet)
- keyboard driver (needs to be started with the interrupt controller)
- `Mutex` and `Semaphore` are empty; `Scheduler::block` / `unblock` are the building blocks

**Design follow-ups**
- the heap as an object (its state is inside liballoc today)
- APIC / I/O APIC driver as a second `InterruptController`, APIC timer as a `TickSource`

**Memory**
- address spaces that are not active (the recursive mapping only reaches CR3's tables)
- PDPT creation for PML4 slots other than the kernel's
- 4 KB pages

**Bigger steps**
- user mode, system calls, processes
- SMP (per CPU schedulers)
- SSE support (save SIMD state on context switches) and `printf("%f")`
- a shell
