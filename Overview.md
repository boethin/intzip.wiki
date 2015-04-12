IntZip is a lossless compression algorithm for strictly increasing lists of unsigned integers.

The algorithm compresses a suitable list of unsigned integers to a (whenever possible) shorter list of the same integer format. That is, given a set of unsigned integers in 16, 32, or 64 bit size, the algorithm may be applied after the list has been sorted by value and provides a reduced list of the same bit size that can be efficently decompressed to the original list. Also efficient random access is possible, i.e., one can tell whether or not a particular integer is contained in the original list without the need of decompressing the whole list.

The compression quality depends on the diversity of a list, rather than the size. Therefore, intzip can produce on increasing integer lists in most cases much better compression results than common compression algorithms. For example:

* The complete list of all 65536 16-bit numbers has a trivial structure and can be compressed to just 6 bytes.

* The list of all ~252K Unicode Code Points (32-bit numbers between 0 and 0x10ffff) doesn't have trivial structure, but contains a lot of contiguous intervals. It can be compressed to a list of ~14K 32-bit integers, i.e. reduced by 95%, while 'gzip --best' applied to the same data does only ~50%.

* There are 91 Fibonacci numbers greater than 1 and less than 2^64. This list is very hard to compress without knowledge of the special construction rule, because the numbers increase enormously fast. Here, IntZip achieves about 24% reduction by way of bit compression, wich is roughly the same reduction as obtained by 'gzip --best' when applied to the same data.

