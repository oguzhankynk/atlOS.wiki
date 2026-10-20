# Scheduler and Threads

The scheduler is **cooperative** by design: a thread runs until it calls
`yield`, `sleep` or `block`, or returns. The 1 ms timer only counts ticks.

There is no global scheduler. A thread is created on a `Threading::Scheduler`
and its entry point receives that scheduler:

```cpp
void worker(Threading::Scheduler& scheduler)
{
    for (int i = 0; i < 10; i++) {
        doSomething();
        scheduler.yield();
    }
} // returning ends the thread

auto* t = new Threading::Thread(scheduler, kernelSpace, worker);
...
delete t;
```

| Call | Effect |
|---|---|
| `yield()` | run the next runnable thread (round robin) |
| `sleep(ms)` | sleep for at least `ms` ticks |
| `block()` / `unblock(tcb)` | wait until someone unblocks the thread |
| `exit()` | end the current thread (also on return) |
| `ticks()`, `taskCount()`, `current()` | state queries |

Each thread has its own 2 MB stack page. When nothing can run, the scheduler
halts the CPU until the next interrupt. Because instances are independent,
the self tests run their own schedulers on a fake tick source and check
sleeping tick by tick.

More: [`docs/scheduler.md`](https://github.com/oguzhankynk/atlOS/blob/development/docs/scheduler.md)
