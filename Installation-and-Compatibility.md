# Installation and compatibility

Install PyPcre into a CPython 3.10 or later environment. Import it in the
main interpreter.

```bash
python -m pip install PyPcre
```

PyPI publishes source distributions. The GitHub Release workflow builds
wheels for CPython 3.10 through 3.14 and free-threaded 3.14 as workflow
artifacts. Linux x86-64 workflow wheels target manylinux with a glibc 2.28
baseline. Those wheels and macOS workflow wheels bundle the pinned PCRE2
runtime. [PyPcre 0.9.0 source files](https://pypi.org/project/PyPcre/0.9.0/#files) · [Release workflow artifacts](https://github.com/ModelCloud/PyPcre/actions/workflows/release.yml)

To install a workflow wheel, download and extract the matching artifact, then
pass the extracted `.whl` file to `python -m pip install`.

## Source builds

On Linux or macOS, install the system PCRE2 development headers and library
before linking to that runtime. Run this command from a checkout.

```bash
python -m pip install .
```

Source builds can link system `libpcre2-8` when available. Set `PYPCRE_BUILD_FROM_SOURCE=1` for a build against the pinned PCRE2 10.46 sources. For example, on a POSIX shell run this command from the checkout.

```bash
PYPCRE_BUILD_FROM_SOURCE=1 python -m pip install --no-cache-dir .
```

Pinned builds need Git and fetch dependency sources when a local checkout is
unavailable. Native Windows source installs select that build by default and
require the Visual Studio C++ Build Tools. Building from a standalone source
archive with pinned dependencies requires access to GitHub. Add
`--force-reinstall` when replacing an existing installation.
[Build commands and environment variables](https://github.com/ModelCloud/PyPcre#building)

## Check the running engine

```python
from importlib.metadata import version

import pcre

print("PyPcre", version("PyPcre"))
print("PCRE2", pcre.pcre_ext_c.get_library_version())

pattern = pcre.compile(r"\w+")
print("JIT for this pattern", pattern.jit)
assert pattern.findall("one two") == ["one", "two"]
```

Pattern syntax and options follow the linked PCRE2 version. For example, Perl-style set expressions such as `(?[[a-z] & [^aeiou]])` and `Flag.ALT_EXTENDED_CLASS` require PCRE2 10.45 or later. A system build on PCRE2 10.42 still runs ordinary patterns. [PCRE2 extended classes](https://www.pcre2.org/doc/pcre2pattern/#_perl_extended_character_classes)

With Unicode properties enabled, PCRE2 10.43 adds nonspacing marks and
connector punctuation to `\w`. That affects both word-class matches and
`\b` boundaries. [PCRE2 word classes](https://www.pcre2.org/doc/pcre2pattern/#generic-character-types)

Automatic JIT uses interpreted matching if the linked library or host cannot run JIT. Use `Flag.NO_JIT` to select the interpreter explicitly. `Flag.JIT` requests JIT and raises on a host without JIT support. Check `pattern.jit` for the specific pattern because an inline `(*NO_JIT)` directive can disable it. [Performance and threading](Performance-and-Threading)

## CPython and re compatibility

PyPcre exposes `prefixmatch()` as an alias for `match()` and `pcre.NOFLAG` as a zero flag across supported interpreters. The set of flags supported by CPython's own `re` is version-dependent. PyPcre accepts compatible `re.RegexFlag` values and native `pcre.Flag` values. [Flags and errors](Flags-and-Errors)

PyPcre uses the PCRE2 engine, so PCRE2's pattern grammar and matching rules apply. The compatibility helpers cover the Python call shapes and common replacement syntax. [Python usage](Python-Usage)
