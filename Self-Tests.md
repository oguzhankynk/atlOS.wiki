# Self Tests

`kernel/tests/selftest.cpp` holds 139 checks. A kernel built with
`ATLOS_SELFTEST=ON` runs them instead of the demo threads and exits QEMU
through the `isa-debug-exit` device:

```sh
scripts/build.sh selftest      # or: ctest --preset selftest
```

Exit code 0 means every check passed, 1 a failed check, 2 a crash, panic or
timeout. The serial log is in `build/selftest/selftest.log`.

Most tests build their own objects instead of using the kernel's: a 64 block
PhysicalMemoryManager, schedulers on a fake tick source, the PIT against a
fake interrupt controller, the VGA console on a RAM buffer, a fake multiboot
memory map. That keeps them deterministic and lets them reach edge cases
(exhaustion, double frees, the exact wake-up tick) without disturbing the
running kernel.

```cpp
static void testSomething()
{
    group("Something");
    CHECK(value == expected);
}
```

More: [`docs/testing.md`](https://github.com/oguzhankynk/atlOS/blob/development/docs/testing.md)
