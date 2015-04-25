_IntZip_ is a lossless compression algorithm for strictly increasing lists of unsigned integers.

A suitable list of integers can be encoded to a (whenever possible) shorter list of the same integer format. An arbitrary set of integers, i.e., a collection of unique numbers where the order does not matter, may be  transformed into suitable input data by way of translation and sorting.

The algorithm applies a combination of differential calculation, run-length encoding and bit compression (see  [Algorithm Description](Algorithm Description) for details). The quality of compression depends on diversity rather than size of input. Therefore, _IntZip_ can produce on suitable integer lists in most cases much better compression results than general compression algorithms. For example:

* The complete list of all 65536 16-bit numbers has a trivial structure and can be compressed to just 6 bytes.

* The list of all ~252K Unicode Code Points (32-bit numbers between 0 and 0x10ffff) doesn't have a trivial structure, but contains a lot of contiguous intervals. It can be compressed to a list of 700 32-bit integers, i.e. reduced by 99.7% (a 'gzip --best' compression of the same data does only ~50%).

* There are 91 Fibonacci numbers greater than 1 fitting into 64 bit. This list is very hard to compress without knowledge of the special construction rule, because the numbers increase enormously fast. Here, IntZip achieves about 32% reduction by way of bit compression, wich is roughly the same reduction as obtained by 'gzip --best' applied to the same data.

