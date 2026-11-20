---
tags:
  - python
  - java
---

# Difference between bytecode in Python and Java

Java bytecode is the distribution format - you compile source to `.class` files
and ship those to run on the JVM. [Python bytecode](./Python_interpreter.md) is
an internal caching mechanism - you ship `.py` source files and Python compiles
them to bytecode (`.pyc`) behind the scenes to speed up subsequent runs. Java
bytecode is the end product; Python bytecode is an implementation detail.
