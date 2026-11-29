---
created: "2025-11-05T11:54:50-08:00"
day: "[[2025-11-05]]"
---

- provides a pool of threads that your code can borrow, then return when they are done
- can paired with a [[java.lang.Runnable]] by borrowing a thread, then calling `Thread::start(Runnable)`
- It's possible to borrow the same thread again, so if you are using them with [[ThreadLocal]] make sure to call `ThreadLocal::remove()` or you will get the previous values.
