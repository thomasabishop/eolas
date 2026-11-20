---
tags:
  - C
---

A `typedef` is an alias for an existing type. It can make complex types easier
to write and provides abstraction.

The syntax:

```c
typedef existing_type new_name;
```

For example:

```c
typedef unsigned int uint_t
```

> The convention is to append `_t` to the variable name to make it easier to
> understand that it is a typedef later in the execution.
