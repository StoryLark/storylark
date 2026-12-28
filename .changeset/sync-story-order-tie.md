---
'storylark-worker': patch
---

Repository sync: a standalone story whose chapter id is not `full` (such as `story`) no longer fails with `order_tie` against its own stored order, and one that names its chapter id is no longer silently skipped.

A book that an interrupted sync left without a recorded source is now finished by the next run, where before it was refused as `book_owned_elsewhere` and blocked the whole sync.
