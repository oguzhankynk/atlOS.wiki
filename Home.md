# atlOS

atlOS is an experimental **x86_64 operating system written in C++17**, built
for learning and research. GRUB2 boots it (multiboot2) into a higher half
kernel that is small enough to read end to end.

## Screens

After boot the shell clears the screen and shows the version, the free memory
and the mounted disks:

![atlOS after boot](images/boot.png)

A shell session: the user programs on the disk, one of them running in ring 3,
the scheduler's tasks and the page table mappings:

![The atlOS shell](images/shell.png)

Both are the VGA text screen in QEMU, taken with
`scripts/take-screenshots.py`; the same output goes to the serial port.

## What works today

- 64-bit higher half kernel (loaded at 4 MB, mapped at `0xFFFFFFFF80000000`)
- GDT with a TSS (double fault stack), IDT, decoded exception reports with a
  backtrace; 8259 PIC and PIT behind driver interfaces
- Physical memory manager (2 MB blocks, 4 KB frames for page tables)
- Virtual memory with 2 MB pages and a recursive page table mapping
- Kernel heap (`kmalloc` / `kfree`, liballoc 1.1)
- Cooperative round robin scheduler: threads, `yield`, `sleep`, `block` / `unblock`
- Synchronization: atomics, wait queues, semaphores, mutexes, condition variables
- PS/2 keyboard and serial input; a kernel shell with file, memory (`md`, `mw`, `vmmap`, `pt`), task, CPU (`cr`, `rdmsr`, `gdt`, `idt`) and device (`in`, `out`, `irq`, `int`, `disk read`) commands
- User programs in ring 3 from the disk (ELF64, `int 0x80`), see [[User Programs|User-Programs]]
- ATA disks (PIO), MBR partitions, FAT16 (read and write) and a VFS (`/disk0/...`)
- Console on COM1 and the VGA text screen, a small freestanding libc
- 706 in-kernel self test checks (with a test disk) and a crash test, run headless in CI

**Latest release: [0.4.0](https://github.com/oguzhankynk/atlOS/releases/tag/v0.4.0)**
([changelog](https://github.com/oguzhankynk/atlOS/blob/development/CHANGELOG.md)).

## Pages

| Page | About |
|---|---|
| [[Getting Started]] | toolchain, build, run, debug |
| [[Architecture]] | boot flow, address space, interrupts, source layout |
| [[Memory Management]] | PMM, VMM, heap |
| [[Scheduler and Threads]] | the cooperative scheduler and its API |
| [[Drivers and Console]] | interrupt controller, timer, serial port, VGA console |
| [[Self Tests]] | running and writing the in-kernel tests |
| [[Code Style and Design]] | WebKit style, clang-tidy, the object/DI design |

The wiki gives the overview. The detailed, versioned documentation lives in
the repository under [`docs/`](https://github.com/oguzhankynk/atlOS/blob/development/docs) and is updated together with the code.
