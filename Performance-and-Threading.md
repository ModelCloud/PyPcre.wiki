# Performance and threading

## JIT and fallback

PyPcre normally attempts JIT when the host supports it. The default falls back to interpreted matching if JIT is unavailable and reports the first such fallback on standard error. `pcre.configure(jit=False)` changes the default for future compilation. `Flag.NO_JIT` selects interpreted execution for a pattern. `Flag.JIT` requests JIT even when the global default is disabled and raises a PCRE2 error if the host cannot provide it. Inline `(*NO_JIT)` can keep a pattern interpreted on a JIT-capable host.

A pattern can report `jit=True` and still run an individual match in the interpreter. One example is exhausting the JIT stack. When interpreting the retry, the engine applies interpreter-specific limits. [JIT stack walkthrough](https://github.com/ModelCloud/PyPcre/blob/main/docs/lastindex-and-jit-stack.md)

| Control | Scope |
| --- | --- |
| `match_limit` | PCRE2 work per search start position, for interpreted and JIT matching. |
| `depth_limit` | Interpreted match depth, including JIT retries. |
| `heap_limit` | Interpreted matching heap in KiB, including JIT retries. |
| JIT stack | JIT workspace, managed separately from the interpreter limits. |

The Python settings are process-wide. A new iterator captures the current
limits at creation, and capture replay uses the limits from the match it
replays. The native C ABI manages its own match state and uses PCRE2 defaults.
Exceeding an applicable Python limit raises a `PcreError` subclass. A scan with
many starting positions can spend more total work than a single match-limit
value. A setting of zero restores the engine default.

## Cache scope

Compiled-pattern and helper caches are thread-local by default. Set `PYPCRE_CACHE_PATTERN_GLOBAL=1` before importing PyPcre to select the global strategy. `pcre.cache_strategy()` reports the strategy. The backend latches this setting at import.

`pcre.set_cache_limit(0)` disables the affected high-level caches. A limit of `None` uses the 256-entry hard ceiling. Oversized inputs bypass retention. `pcre.clear_cache()` clears current-context caches and invalidates other live workers' high-level caches when they next use them. Native scratch storage remains thread-scoped. Keeping and reusing a compiled `Pattern` avoids repeated compilation regardless of cache size.

Matching and finding can retain an independent export of contiguous views
backed by exact `bytes`. Other buffer subjects can require a full snapshot.
A 200 MiB mutable mapping can therefore add approximately 200 MiB of
allocation for a match call. Consider smaller input chunks when the pattern
permits independent chunk boundaries.

## Parallel mapping

Use `Flag.THREADS` when compiling, or set `pcre.configure_threads(enabled=True)` before compiling to select automatic mode. Automatic threshold sizing uses characters for text and bytes for buffer subjects. An individual pattern's policy can be changed with its threading methods. Changing the global default governs subsequent compilation.

`parallel_map()` supports `match`, `search`, `fullmatch`, and `findall`. Results stay in input order. Small batches, nested maps, single-worker lookups, and hosts below the worker threshold can run inline. Larger batches can reuse the default pool and one alternate worker-count pool. The resolved worker count is capped by the host's policy. A forked child creates its own executor on first use.

`configure_thread_pool(preload=True)` constructs the executor in advance.
Its worker threads start when it receives work.

With free-threaded CPython, check the active runtime after importing the libraries used by the worker. Normal CPython can also use the executor, and long native matching can release its GIL. The measured speedup depends on subject length, operation, per-match result allocation, and runtime mode.

```python
import pcre

pattern = pcre.compile(r"\d+", pcre.Flag.THREADS)
assert pattern.parallel_map(["a1", "b22"], method="findall") == [["1"], ["22"]]
pcre.shutdown_thread_pool()
```

[Python API reference](Python-API) · [Native C ABI](Native-C-ABI)
