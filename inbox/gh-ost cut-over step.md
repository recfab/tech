---
aliases:
  - Atomic Swap
---
# gh-ost

## Cut-over step

https://git.hubteam.com/HubSpot/gh-ost/blob/master/doc/cut-over.md

A cutover is the final step of a migration where the "ghost" table that it operates on is swapped for the real table. Also called an "Atomic Swap".

In a non-atomic swap, like used in Facebook Online Schema Changes, the original table is renamed, and the ghost table is renamed to match the original table. This means that the table will not exist for a brief moment, potentially causing queries to fail.

gh-ost uses an "atomic, two-step blocking swap" to overcome this by using a "sentry table" to prevent the RENAME command from completing
