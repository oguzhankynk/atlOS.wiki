# Scheduler and Threads

The scheduler is **cooperative** by design: a thread runs until it calls
`yield`, `sleep` or `block`, or returns. The 1 ms timer only counts ticks.

A thread finds its scheduler through the **current task**
(`Threading::currentTask()`, set on every switch): `Threading::yield()`,
`sleep(ms)` and `exitThread()` act on the running thread's scheduler, and
`Thread(entry)` goes to the caller's scheduler.

```cpp
void worker()
{
    for (int i = 0; i < 10; i++) {
        doSomething();
        Threading::yield();
    }
} // returning ends the thread

auto* t = new Threading::Thread(worker);
...
delete t;
```

Several schedulers can exist; the self tests build their own on a fake tick
source. `Thread(scheduler, space, entry)` names the scheduler and the
address space of the stack explicitly.

The sync objects use the current task the same way, so they are plain
values: `Sync::Semaphore sem(0, 1);`, `Sync::Mutex m;`,
`Sync::ConditionVariable cv;`.

| Call | Effect |
|---|---|
| `yield()` | run the next runnable thread (round robin) |
| `sleep(ms)` | sleep for at least `ms` ticks |
| `block()` / `unblock(tcb)` | wait until someone unblocks the thread |
| `exit()` | end the current thread (also on return) |
| `ticks()`, `taskCount()`, `current()` | state queries |
| `Threading::currentTask()`, `currentScheduler()` | the running task and its scheduler |

Each thread has its own 2 MB stack page. When nothing can run, the scheduler
halts the CPU until the next interrupt.

More: [`docs/scheduler.md`](https://github.com/oguzhankynk/atlOS/blob/development/docs/scheduler.md)
