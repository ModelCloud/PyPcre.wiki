# Python API reference

Import the high-level API as `import pcre`. Signatures below omit type annotations. `flags` accepts a native `Flag`, a compatible `re.RegexFlag`, an integer bitmask, or an iterable of accepted flag values. See the [flag contexts](Flags-and-Errors).

## Module functions

| Signature | Result |
| --- | --- |
| `compile(pattern, flags=0)` | Compiled `Pattern`. A previously compiled PyPcre pattern can be reused. |
| `match(pattern, string, flags=0)` | First match at the starting position, or `None`. |
| `prefixmatch(pattern, string, flags=0)` | Alias-style entry point for `match`. |
| `search(pattern, string, flags=0)` | First match anywhere in the subject, or `None`. |
| `fullmatch(pattern, string, flags=0)` | Match covering the whole subject, or `None`. |
| `finditer(pattern, string, flags=0)` | Iterator over nonoverlapping `Match` values. |
| `findall(pattern, string, flags=0)` | List of whole matches, single capture values, or capture tuples according to the number of capturing groups. Unmatched captures become empty values. |
| `split(pattern, string, maxsplit=0, flags=0)` | Parts between matches, including captured delimiters. |
| `sub(pattern, repl, string, count=0, flags=0)` | Subject with replacements applied. |
| `subn(pattern, repl, string, count=0, flags=0)` | Pair of replaced subject and substitution count. |
| `escape(pattern)` | Escapes special characters with `re.escape` semantics. |
| `template(pattern, flags=0)` | Deprecated compatibility entry point. Use `compile()` for new code. |
| `parallel_map(pattern, subjects, *, method="search", flags=0, pos=0, endpos=None, options=0, max_workers=None)` | List in subject order. Supported methods are `match`, `search`, `fullmatch`, and `findall`. |

Passing a high-level `Pattern` to `compile()` returns that wrapper.
`Flag.THREADS` and `Flag.NO_THREADS` update its policy. On current main,
compiling the original pattern text or bytes uses the policy requested by the
flags and defaults even after a cached wrapper's policy changes.

Use bound lookup methods to pass search bounds or execution options. Replacement strings support numbered references, named references and escaped backslashes. A replacement can be a callable receiving a `Match`. `count` and `maxsplit` are platform-sized signed integers. Zero permits all substitutions or splits and a negative value permits none.

## Pattern

Create a `Pattern` with `pcre.compile()`. All of these lookups accept the same arguments.

- `match(subject, pos=0, endpos=None, *, options=0)` and `prefixmatch(subject, pos=0, endpos=None, *, options=0)`
- `search(subject, pos=0, endpos=None, *, options=0)`
- `fullmatch(subject, pos=0, endpos=None, *, options=0)`
- `finditer(subject, pos=0, endpos=None, *, options=0)`
- `findall(subject, pos=0, endpos=None, *, options=0)`

Additional methods are `split(subject, maxsplit=0)`, `sub(repl, subject, count=0)`, `subn(repl, subject, count=0)`, and `parallel_map(subjects, *, method="search", pos=0, endpos=None, options=0, max_workers=None)`. `enable_threads()`, `enable_auto_threads()`, and `disable_threads()` set that wrapper's threading policy.

With threading disabled, `parallel_map()` raises `RuntimeError`. Bound lookups
such as `search()` can still be called inline.

On current main, `copy.copy(pattern)` and `copy.deepcopy(pattern)` create
wrappers that share the compiled native program and can change their threading
policies independently.

| Attribute | Meaning |
| --- | --- |
| `pattern` | Pattern text or bytes as passed to the engine after any enabled escape translation. |
| `flags` | Effective native compile options, including applicable leading inline settings. |
| `jit` | Whether the pattern has JIT code enabled. An individual execution can still fall back. |
| `groups` | Number of captures, excluding group zero. |
| `groupindex` | Mapping from capture names to indices. |
| `thread_mode` | Policy name `"disabled"`, `"enabled"`, or `"auto"`. |
| `use_threads` | True for the explicitly enabled mode. |

## Match

`group(*groups)` returns the whole match when called without arguments. For one selection it returns that group's value and for multiple selections it returns a tuple. `match[group]` selects one group. Group selectors accept names, integers, and objects implementing `__index__`. An unmatched capture returns `None`.

An unknown group selector raises `IndexError`. An unhashable selector can raise `TypeError` when the pattern has named groups.

`groups(default=None)` returns the numbered captures. `groupdict(default=None)` returns named captures. Both use the supplied default for unmatched captures. `start(group=0)`, `end(group=0)`, and `span(group=0)` return offsets or `-1` markers for an unmatched capture. `expand(template)` substitutes capture references in a replacement template.

`re` is the pattern used to produce the match. `string` exposes the original subject. `pos` and `endpos` describe the search range. `regs` provides every span including group zero. `lastindex` and `lastgroup` describe the last capture, with `None` when no capture or corresponding name is available. PyPcre may replay the match to recover the last capture. [Capture replay and fallback](https://github.com/ModelCloud/PyPcre/blob/main/docs/lastindex-and-jit-stack.md)

## Runtime controls

| Signature | Effect |
| --- | --- |
| `configure(*, jit=None, compat_regex=None)` | Updates compilation defaults and returns the effective default JIT setting. |
| `configure_match_limits(*, match_limit=None, depth_limit=None, heap_limit=None)` | Updates Python match limits and returns a dict of current settings. `None` leaves a value unchanged, and zero restores the engine build default. |
| `configure_threads(*, enabled=None, threshold=None)` | Updates automatic threading settings and returns the enabled default. |
| `configure_thread_pool(*, max_workers=None, preload=False)` | Configures the default pool size and returns the effective worker cap. |
| `shutdown_thread_pool(*, wait=True)` | Retires the current default and override executors. |
| `cache_strategy(strategy=None)` | Returns the import-time strategy. A supplied strategy checks the active setting. |
| `set_cache_limit(limit)` | Changes the cache limit in the active cache context. |
| `get_cache_limit()` | Returns the configured limit for the active cache context. |
| `clear_cache()` and `purge()` | Clears the high-level caches and current native scratch caches. |

[Performance and threading](Performance-and-Threading) explains cache scopes, pooling, and matching limits. [Flags and errors](Flags-and-Errors) covers `Flag`, the aliases, `PcreError`, `error`, `PatternError`, `PcreErrorCode`, both error registries, and the generated exception classes.

## Native Python backend

The extension is importable as `pcre_ext_c` and available as `pcre.pcre_ext_c`. The recommended Python matching surface is the high-level API described above. The raw backend uses PCRE2 flags and has its own pattern type and default handling.

- `compile(pattern, flags=0, *, jit=None)` returns a raw pattern. `match(pattern, subject, flags=0, *, jit=None)`, `search(...)`, `fullmatch(...)`, and `findall(...)` provide direct native calls. The raw pattern has `match`, `search`, `fullmatch`, `finditer`, `findall`, `split`, and `substitute(subject, replacement, count=0)`. Raw substitution uses PCRE2 replacement syntax. Raw pattern attributes are `pattern`, `pattern_bytes`, `flags`, `jit`, `groupindex`, and `capture_count`.
- `configure(jit=None)` gets or changes the raw JIT default. `configure_match_limits()` configures the Python match limits. `escape(pattern)` implements the shared escaping behavior. `translate_unicode_escapes(pattern, options=Flag.UTF)` translates supported escapes in a text pattern using the supplied native options.
- `get_library_version()` reports the linked runtime. `get_allocator()` reports the active allocator. `get_cache_strategy()` reports the strategy and `set_cache_strategy(name)` checks it. `clear_pattern_cache()` clears the raw compile cache for the active context.
- `get_match_data_cache_size()`, `set_match_data_cache_size(size)`, `get_match_data_cache_count()`, and `clear_match_data_cache()` inspect and manage the match-data cache. `get_jit_stack_cache_size()`, `set_jit_stack_cache_size(size)`, `get_jit_stack_cache_count()`, and `clear_jit_stack_cache()` do the same for JIT stacks. `get_jit_stack_limits()` returns the configured starting and maximum bytes for new stacks. `set_jit_stack_limits(start, maximum)` changes those values.
- `pcre.__version__` identifies the installed PyPcre build. `pcre._cpu_ascii_vector_mode()` is a backend diagnostic. `pcre._abi` and `pcre_ext_c._abi` expose the [C capsule](Native-C-ABI).

[Python usage](Python-Usage) has runnable examples.
