Everything in python is an object. That means `int, float, bool` too!

`# for single-line comments.` 

Use `//` for integer division. `**` for exponentiation.

Accessing an undefined value is an error.

`'Single quote'` and `"double quote"` both can be used for strings. 

Use triple quotes for multi-line strings. Also, works as multi-line comments.

`''' multi`

`line`

`comments or strings '''`

Iterables are collections or containers that allow you to iterate over its contents. 
Iterator is the object that provides the functionality for iterating. Every iterator is also an iterable. 
`itr(obj)` returns an iterator over the obj. `next(itr_obj)` returns next element.
`itr(itr_obj)` returns the itr_obj back as is.

Iterators are lazy.

Sequences are iterables that store data sequentially. Efficient indexing.
__E.g:__ Lists, Strings, Tuples.

`for in obj:    ...` 
statement calls iter(obj) under the hood.

Strings, tuples are immutable. Lists are mutable.

`print("This string ends with ',' instead of a newline", end=",")`

# Built-in functions

`dir()` returns list of names in current scope. 
`help()` spits out documentation available for that argument.

`enumerate(['A', 'B', 'C'])` returns an enumerate object pairing each string with a constant/index.
__Idiom__: `for indx, val in enumerate(['A', 'B', 'C']):    print(indx, val)`

`chr(97)` returns "a", `ord("a") returns 97.
`str(obj)` returns string version of the object.

`tuple(itrbl)`, `set(itrbl)`, `list(itrbl)` take any iterable and return corresponding obj.

To create dicts: `dict(one=1, two=2, three=3)`, or `dict([("one", 1), ("two", 2), ("three", 3)])`, or `dict(another_dict)`, or `dict(another_dict, additional_key1=1, additional_key2=2)`.

`divmod(a, b)` returns `(a // b, a % b)` for integers.
`abs()`, `pow(1000, 123 [,12])` computes `(1000 ** 123) mod 12` efficiently,

`int("1010", 2)` converts str to an integer of base 2 i.e. `10` (default base is 10).
`float("10209.78")` returns equivalent float value. Always base 10, of course.

 `bin(10)` returns `"0b1010"`. Use `format(10, 'b')` to eliminate the prefix `"0b"`.
Similarly, `hex(n)` and `oct(n)` exist.

`map(func, itrbl1, itrb2, ....)`, `zip(itrbl1, itrbl2, ...)`.

`max(1, 2, 3, ....)` and  `max([1, 2, 3])` and `max([obj1, obj2, obj3], key=lambda obj: obj[sort_key], defualt = default_value)`

`len(s)` returns the length of the sequence type.

`reversed(seq)` returns an iterator that lets you iterate in reverse order.

`sorted(["Adnb", "aBjs"], key=str.lower, reverse=True)` returns __new__ reverse sorted list using `key(elem)` as sort-priority of an element.

`round()` rounds a number.

`sum(itrbl, start=0)` returns summation over all elements and the start.

Common operations on all iterables: `in`, `not in`, `all`, `any`, `filter(filterFunc, ls)`

# Lists

`[1, 2, 3, 4]` or `list((1, 2, 3, 4))`

Some common operations:  (returns an iterator object, not iterable),

append, extend, copy, sort, reverse, 

# Range

range is an immutable _sequence_ type. Stores only start, stop and step attributes. Memory-efficient than lists.




