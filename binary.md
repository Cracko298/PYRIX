# Binary data and five additional Python modules

Back to the [README](../README.md).

Pyxis 1.0.12 supports the following native implementations through its AuroraOS C SDK runtime. Imports bind at compile time.

## Binary sequences

- **bytes** is immutable. Construct it with a byte literal, a length, a
  list of integers, another binary sequence, or a string and an encoding.
  It supports indexing, slicing, iteration, comparisons, membership,
  concatenation, repetition, hex conversion, search, replacement, join,
  and split with a separator.
- **bytearray** owns mutable storage. It supports item assignment and
  deletion, append, extend, insert, pop, remove, clear, copy, reverse,
  hex conversion, and text decoding.
- **memoryview** borrows a one dimensional byte buffer. Indexing and
  slicing share storage. Views from bytes are read only, while views from
  a bytearray can write back to it. Use release() to allow resizing the
  bytearray while a view variable is still in scope.
- **read_bytes**, **write_bytes**, and **append_bytes** work with raw SD
  file contents. Read operations also support bundled data assets.
- **str.encode** and **bytes.decode** support strict UTF-8, ASCII, and
  Latin-1. **int.to_bytes** and **int.from_bytes** support big and little
  endian, with optional signed packing. Integers remain 32-bit.

Binary slicing is one dimensional. Slice assignment and memoryview
casting, shapes, and Python's general buffer protocol are unavailable.
Binary file operations read or write whole files. Files and byte buffers
must fit the configured app heap.

~~~python
raw = bytearray(b"\x00\xff\x17")
base = memoryview(raw)
view = base[::-1]
view[0] = 0x2a
print(bytes(raw).hex())  # 00ff2a
view.release()
base.release()
raw.append(7)
~~~

## Module coverage

| Module | Available APIs | Compatibility limits |
|---|---|---|
| re | compile, search, match, fullmatch, findall, finditer, split, sub, subn, escape. Compiled patterns, numeric and named captures, and the IGNORECASE, MULTILINE, DOTALL, VERBOSE, and ASCII flags. | Uses PCRE2 over UTF-8 strings. Match offsets count bytes. finditer returns a list. findall supports zero or one capturing group. Bytes patterns and replacement callbacks are unavailable. |
| collections | deque with optional maxlen, Counter, defaultdict, and OrderedDict. | Containers are typed. Counter keys are ints or strings. defaultdict factories are int, float, bool, str, or list. namedtuple, ChainMap, and collections.abc are unavailable. |
| itertools | count, repeat, cycle, chain, islice, pairwise, compress, accumulate, batched, combinations, combinations_with_replacement, permutations, and product. | count uses int32. accumulate adds numbers. batched yields lists. Combination and permutation sizes must be integer literals up to 64. product accepts two lists. Python callback adapters, groupby, tee, and zip_longest are unavailable. |
| pathlib | Path, Path.cwd(), slash joining, joinpath, parent, name, stem, suffix, with_name, with_suffix, absolute, exists, is_file, is_dir, iterdir, mkdir, unlink, rmdir, rename, and text and byte I/O. | Paths use slash-separated SD names. iterdir returns a list. Permissions, symlinks, Windows paths, globbing, and opened file objects are unavailable. |
| zipfile | ZipFile modes r, w, x. ZIP_STORED and ZIP_DEFLATED. is_zipfile, namelist, infolist, getinfo, read, write, writestr, testzip, extract, extractall, and close. | Uses classic ZIP. Archives are buffered in the heap. Explicitly call close to write an archive. ZIP64, append, encryption, and other compression methods are unavailable. Member names are interpreted as UTF-8 or raw bytes from the header. Extraction rejects absolute paths, traversal, and symlink entries. |

SD operations report I/O failures with return values such as `False`
or `None`. Pyxis has no Python exception handlers or `with` blocks.
See the [API reference](api/api.html) for call signatures.

## Regex and collections

Use `re.findall()` to pull tokens out of text. A `Counter` groups them by
value. Give a `deque` a maximum length when it should keep only the newest
entries.

~~~python
import re
from collections import Counter, deque

names = re.findall(r"[a-z]+", "harbor:3 harbor:5 island:7")
counts = Counter(names)
print(counts.most_common(2))
recent = deque(["harbor", "island"], maxlen=2)
recent.append("cove")
print(list(recent))
~~~

## Lazy iterators

An iterator produces a value when a loop or `next()` asks for it.
`count()` has no final value, so take a slice of it before calling
`list()`.

~~~python
from itertools import count, islice

for n in islice(count(10, 5), 4):
    print(n)
~~~

## ZIP files

~~~python
from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

out = Path(app_dir()) / "example.zip"
archive = ZipFile(out, "w", compression=ZIP_DEFLATED)
if archive is not None:
    assert archive.writestr("packet.bin", b"\x00\xff\x2a")
    assert archive.close()

archive = ZipFile(out)
if archive is not None:
    packet = archive.read("packet.bin")
    if packet is not None:
        print(packet.hex())
    archive.close()
~~~
