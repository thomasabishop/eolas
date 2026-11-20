---
tags:
  - C
---

# The `char` data type in C

> A `char` is simply a 1-byte integer type that happens to be commonly used for
> storing characters

Don't get fixated on `char` _designating a character_. While it is mostly used
for this, it is better understood as the _smallest integer type_ C provides (1
byte). As C is so low-level there is a closer connection to data types just
being binary numbers. Hence `h`, `!` and `6` are all stored as 8-bit binary
numbers.

As `char` uses 8 bits, you can represent/encode $2^8$ values (256).

A _signed_ char (which is the default in C) allows for negative values hence it
can be used to [encode](./Binary_encoding.md) the numbers -128 - 127.

An _unsigned_ char gives you a greater positive range, 0 - 255.

Now, when you actually want to store a textual character, the number
corresponding to the `char` is looked up in the
[ASCII](./Binary_encoding_of_text.md) table, e.g. `65` would be `A`.

This is the only difference. In both cases a `char` is an 8-bit number, it's
just with actual characters, you are running it through ASCII.

This can be demonstrated by using the format specifiers for `char` and `int`
against a `char`:

```c
char a_char = 65;
printf("%i\n", aChar) // 65
print("%c\n", aChar) // A
```

## Strings

Unlike higher-level languges like Python, there is no independent string type in
C: **strings are just arrays of `char`**.

In order for the array of `char` to be understood as a string, the convention is
to apply a null terminator ('\0') as the final element.

Thus the string 'Thomas' would be declared:

```c
char name[] = "Thomas"
```

In memory this would actually be:

```
'T' 'h' 'o' 'm' 'a' 's' '\0'
```

With each char corresponding to an ASCII number apart from the null which would
just be `0000 0000`.

The more formal way of doing this would be:

```c
char word[6] = {'H', 'e', 'l', 'l', 'o', '\0'}
```

### String literals

In practice, if you just want quick access to a string, where you don't need to
modify the individual characters later, you can just use a direct pointer
definition:

```c
char *name = "Thomas";
```

And then to use it later just use `name` (no `*`). In this scenario, the string
is a string literal and is stored as read-only. It can be redefined (the pointer
can point to something else) but it's not mutable itself.

More info in [Pointers in C](./Pointers_in_C.md).

Note that the `*` in the declaration is part of the type definition, it's
signalling that its a pointer to a string literal, it's not
referencing/dereferencing or doing anything to the bytes.

Technically you could write:

```c
char* name = "Thomas"
```

This would be clearer but it is not the convention.
