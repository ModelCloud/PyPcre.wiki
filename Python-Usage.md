# Python usage

## Match and inspect captures

```python
import pcre

pattern = pcre.compile(r"(?P<key>\w+)=(?P<value>\d+)")
match = pattern.search("port=8080 timeout=30")
assert match is not None
assert match.groupdict() == {"key": "port", "value": "8080"}
assert match.span("value") == (5, 9)
assert pattern.findall("port=8080 timeout=30") == [("port", "8080"), ("timeout", "30")]
assert pattern.fullmatch("port=8080") is not None
```

`match()` and `prefixmatch()` match at the starting position. `search()` scans for the first match in the permitted range. `fullmatch()` requires the match to cover the effective range. Bound lookup methods accept `pos` and `endpos` and report offsets relative to the original subject. `finditer()` yields matches lazily. `findall()` returns strings or bytes, or tuples when the pattern has multiple captures.

## Substitute and split

```python
import pcre

pattern = pcre.compile(r"(?P<label>\w+): (?P<value>\d+)")
text = "apples: 3, pears: 5"
assert pattern.sub(r"\g<label>=\g<value>", text) == "apples=3, pears=5"
assert pattern.subn(lambda match: match["value"], text, count=1) == ("3, pears: 5", 1)
assert pcre.split(r"(,\s*)", text) == ["apples: 3", ", ", "pears: 5"]
```

`count=0` and `maxsplit=0` mean unlimited. A callable receives a `Match` and may return `None` to delete the match. Text substitutions return `str`. Bytes substitutions return `bytes` and accept bytes-like replacement data. Parenthesized split delimiters add captures to the output.

## Use text, bytes, and buffers

Text enables UTF and Unicode properties by default. Text offsets are character indices. Bytes patterns disable those defaults and use offsets in bytes. Contiguous buffer-protocol subjects are matched against their raw bytes. A call normally snapshots mutable or externally backed buffers, so memory use grows with the size of the subject. [Performance and threading](Performance-and-Threading)

```python
from array import array

import pcre

assert pcre.findall(r"\w+", "café") == ["café"]
assert pcre.findall(r"\w+", "café", pcre.ASCII) == ["caf"]
assert pcre.findall(br"\d+", array("B", b"id=101")) == [b"101"]
```

In PyPcre 0.9.0, `pcre.ASCII` suppresses the Unicode-property default while
retaining UTF interpretation for text. Text retains Unicode case equivalence
with `pcre.IGNORECASE`. For example, `[a-z]` matches the Kelvin sign with
both flags in 0.9.0. Published 0.8.0 returns `None` for that lookup.
[PCRE2 Unicode matching](https://www.pcre2.org/doc/pcre2unicode/)

`Flag.NO_UTF` suppresses the default UTF setting in 0.9.0. Effective non-UTF
text matching accepts ASCII subjects. Use a bytes pattern and subject for
byte-oriented work.

For patterns containing Python-style Unicode escapes, opt into translation. The PCRE2 form is normally `\x{...}`.

```python
import pcre

pattern = pcre.compile(r"\U0001F600", pcre.Flag.COMPAT_UNICODE_ESCAPE)
assert pattern.fullmatch("😀") is not None
```

## Use match-time options and parallel mapping

```python
import pcre

pattern = pcre.compile(r"(?P<empty>)|(?P<word>\w+)")
match = pattern.search("alpha", options=pcre.Flag.NOTEMPTY_ATSTART)
assert match is not None and match["word"] == "alpha"

results = pcre.parallel_map(
    r"\w+", ["one", "two"], method="findall", flags=pcre.Flag.THREADS
)
assert results == [["one"], ["two"]]
```

Bound lookups accept execution options through `options=`. Compile-time flags use `flags=`. These contexts can assign different meanings to the same bit. `parallel_map()` preserves input order and chooses inline execution or the shared pool based on the pattern and workload. [Flags and errors](Flags-and-Errors) · [Performance and threading](Performance-and-Threading)

Call ordinary bound methods in a loop for explicit inline execution.

```python
import pcre

pattern = pcre.compile(r"\d+", pcre.Flag.NO_THREADS)
subjects = ["a1", "b22"]
assert [pattern.findall(subject) for subject in subjects] == [["1"], ["22"]]
```

Use explicit compile flags for separate threaded and inline workflows.
If a 0.8 application changes a cached wrapper through `disable_threads()`
or `enable_threads()`, a later compilation with the same source and flags can
reuse that modified wrapper. PyPcre 0.9.0 keeps later source compilations
consistent with their requested policy.
