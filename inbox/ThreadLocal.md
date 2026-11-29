---
created: "2025-11-05T11:50:35-08:00"
day: "[[2025-11-05]]"
---

- conceptually equivalent to a ConcurrentHashmap with the thread as the key
- be careful when using alongside [[ThreadPool]] because it's possible to borrow the same thread from the pool. If you didn't call `ThreadLocal::remove`
