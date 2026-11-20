---
tags:
  - linux
  - procedural
---

I used the following pattern to remove new lines and blank spaces:

```sh
tr -ds '\n'  " "
```

Everything after the flags are considered an array. You can multiply actions on
the same target or attack two different targets such as is the case with this
example.

First flag is "delete". In the exsample this deletes new lines. Second flag is
"squeeze repeats". In the example this removes all repeated spaces.

```sh
ls | tail | tr -s a z

# zpple.txt
# pzckzge.json
```

In this example, squeeze replaces all instances of 'a' with 'z'
