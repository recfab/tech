---
website: https://taskwarrior.org
---
# Task Warrior

Task Warrior is a command line task manager

Rather than a "traditional" CLI interface with flags and such, it has a sort of **natural language syntax**.

```shell
$ task add example task due:eod
...
$ task list
```

It supports metadata like fields (including custom fields) and tags, which enable features like bulk editing. 
This is an example from the docs ([Syntax § Modifications](https://taskwarrior.org/docs/syntax/#modifications)) which finds all tasks which have the tag `home` and are in the `pending` status, and marks them as high priority and due at the end of the month:

```shell
task +home status:pending modify priority:H due:eom
```

It has an internally calculated urgency metric which it uses to determine the sort order of your task list so you know what to work on next.
I don't understand it fully, but I it takes into account things like tags, priority, whether it's part of a project and whether it blocks any other tasks.
The basic idea is that each of those things have an "urgency coefficient" which get summed.
You can override these rules or define your own--including for _user defined attributes_ i.e. custom fields.

## References

- [[Bret Martineau - Think Like Me (Or Dont) -- Taskwarrior series]]
- [Taskwarrior - Command Line Syntax - Taskwarrior](https://taskwarrior.org/docs/syntax/)
- [Taskwarrior - Context - Taskwarrior](https://taskwarrior.org/docs/context/)