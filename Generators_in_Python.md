---
tags:
  - python
---

## What is a generator?

A generator is a function that produces a sequence of values lazily, one at a
time and only when asked, instead of computing them all up front.

It can pause partway through, hand a value back to the caller, and pick up where
it left off on the next request, keeping its local state between calls.

They're useful for large or infinite sequences, streaming data and pipelines,
because you never hold the whole sequence in memory.

## Usage in Python

Any function containing `yield` becomes a generator function. Calling it returns
a generator object, which is an iterator.

```py
def count_up(n):
    i = 0
    while i < n:
        yield i      # pause here, hand i to the caller
        i += 1       # resume here on next()
```

To get each discrete value that is generated:

```py
g = count_up(3)
next(g)  # 0
next(g)  # 1
next(g)  # 2
next(g)  # raises StopIteration
```

The generator is paused at `yield` until the the consumer calls `next()`.

To get all values as a loop:

```py

for x in count_up(3):      print(x)
```

Loops call `next()` and handle `StopIteration` for you.

## My usage

I have recently used a generator to create a polling mechanism. To get the state
of a process once every second, indefinitely:

```py
while True:
    state = self.rig_controller.get_state()
    yield app_info(state["freq"], state)
    time.sleep(self.interval)
```
