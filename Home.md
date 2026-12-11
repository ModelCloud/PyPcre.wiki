Welcome to the PyPcre wiki!

PyPcre is an 8-bit PCRE2 binding for CPython. Its Python API follows the shape of `re`, adds PCRE2 syntax and runtime controls, and exposes a native capsule for C consumers.

- [Installation and compatibility](Installation-and-Compatibility) covers CPython releases, wheels, source builds, PCRE2 versions, and JIT availability.
- [Python usage](Python-Usage) shows compiled patterns, capture and replacement behavior, Unicode, buffers, and parallel mapping.
- [Python API reference](Python-API) covers module functions, `Pattern`, `Match`, and low-level backend diagnostics.
- [Flags and errors](Flags-and-Errors) covers compile and execution options, compatibility aliases, and PCRE2 diagnostics.
- [Performance and threading](Performance-and-Threading) covers JIT, interpreter fallback, matching limits, caches, and worker pools.
- [Native C ABI](Native-C-ABI) covers the capsule, ABI versions, ownership, offsets, and threading.
- [Native C example](Native-C-Example) shows capsule loading and all three native iteration styles.

PyPI publishes PyPcre 0.8.0, which uses C ABI v2. Current `main` is the
unreleased 0.9 series and uses C ABI v3. The reference documents `main` and
marks relevant release differences. Check your installed distribution version
with `python -c 'from importlib.metadata import version; print(version("PyPcre"))'`.
[0.9.0 development notes](https://github.com/ModelCloud/PyPcre/blob/main/CHANGELOG.md#090) · [Published releases](https://github.com/ModelCloud/PyPcre/releases)
