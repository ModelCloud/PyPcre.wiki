# Native C ABI

Include the installed `pcre/include/pypcre_abi.h`. Load the `_abi` attribute of the `pcre_ext_c` module using an attached Python thread state. With that capsule and `PYPCRE_ABI_CAPSULE`, call `PyCapsule_GetPointer` to obtain the versioned `PyPcreApi` table. The name inside the capsule is `pypcre._abi`. The table has static storage. Its Python module and capsule references can be released after loading. [Installed header source](https://github.com/ModelCloud/PyPcre/blob/main/pcre/include/pypcre_abi.h)

| ABI | Availability | Function pointers |
| --- | --- | --- |
| 1 | [PyPcre 0.7.0 header](https://github.com/ModelCloud/PyPcre/blob/v0.7.0/pcre/include/pypcre_abi.h) | `compile`, `free`, `next_match`, `capture_count` |
| 2 | [PyPcre 0.8.0 header](https://github.com/ModelCloud/PyPcre/blob/v0.8.0/pcre/include/pypcre_abi.h) | Adds `for_each_match` |
| 3 | [Current main header](https://github.com/ModelCloud/PyPcre/blob/main/pcre/include/pypcre_abi.h) | Adds `iterator_create`, `iterator_next`, and `iterator_free` |

Check `api->version` before reading optional members. A client that supplies compatibility paths can use the v1 prefix on any currently documented version, then select the v2 or v3 entries when available. Use a header that includes every member referenced by the consumer. Consumers that target only the compiled header version can require equality with `PYPCRE_ABI_VERSION`.

The function notes below describe current main. The 0.7.0 and 0.8.0 releases
reject zero-length pattern input. Native scans in 0.7.0 also require an
allocatable JIT stack. For systems with PCRE2 built without JIT, use ABI v2
or later for native scans.

`PYPCRE_UTF` and `PYPCRE_UCP` name the UTF and Unicode-property compile bits.
The capsule enables UTF and normally implies UCP. With `PCRE2_LITERAL`,
compilation enables UTF and leaves UCP off. Supplying both `PCRE2_LITERAL`
and `PCRE2_UCP` explicitly is an error. Additional compile options use the
linked PCRE2 library's 32-bit option values.

## Functions and ownership

| Function | Inputs, ownership, and result |
| --- | --- |
| `compile(pattern, length, options, errbuf, errcap)` | Reads `length` UTF-8 bytes, with a non-null pointer even at length zero. Returns an owned `pypcre_pattern *` or `NULL`. A diagnostic can include a byte offset. A diagnostic is written only when available, `errbuf` is non-null, and `errcap` is positive. Initialize the buffer if you plan to read it on every failure. With `options=0`, UTF and UCP are enabled. |
| `free(pattern)` | Releases one owned reference. Keep a live reference for any in-progress call using the pattern. |
| `capture_count(pattern)` | Returns the number of compiled captures, excluding the whole match. |
| `next_match(pattern, subject, length, &offset, &start, &end)` | Scans from the supplied byte offset on the caller-owned subject. Returns `1` with a span and advances the offset, `0` on exhaustion, or `-1` on error. Initialize the offset on the first call, normally to zero. |
| `for_each_match(pattern, subject, length, callback, context)` | Calls a C callback with each match span while the caller-owned subject stays unchanged. The callback receives `context`, start, and end. Return a nonzero value to stop successfully. The API returns `0` on completion or a callback stop, and `-1` on error. |
| `iterator_create(pattern, subject, length)` | Copies the subject and retains the pattern. Returns an owned iterator or `NULL`. The caller may release its original subject storage and pattern reference after success. Matching state is allocated on the first pull. |
| `iterator_next(iterator, &start, &end)` | Returns `1` with the next span, `0` on exhaustion, or `-1` on error. Exhaustion and match failure are terminal and release the snapshot, internal match state, and retained pattern. Oversized match data is released between pulls. |
| `iterator_free(iterator)` | Releases the iterator handle and any resources it still owns. Call it after exhaustion, error, or early stop. |

Spans are half-open byte offsets, including for UTF-8 subjects. The API is intended for nonempty spans and reports whole-match offsets. Scan failures use a generic native status. A valid call uses a live handle and valid input and output pointers. For normal UTF matching, supply valid UTF-8 data to `next_match` and start at a character boundary. Its JIT fast path relies on both conditions. Use the callback or iterator for repeated scans to reuse immutable-subject validation. Inputs passed with a tolerant UTF option can require additional validation. [PCRE2 JIT reference](https://www.pcre2.org/doc/pcre2jit/)

## GIL and concurrency

Capsule discovery requires a Python thread state attached to CPython's main
interpreter. Finish native calls and release all pattern and iterator handles
before shutting down the embedding interpreter. Calls through the returned
table can run with the GIL released. Patterns are immutable and a live pattern
can be shared across threads. Borrowed scans reuse thread-local scratch, and
each pull iterator owns its match state. Synchronize calls and destruction
for a shared iterator, or give each worker its own iterator. Keep caller-owned
subjects unchanged during borrowed scans.

The `pypcre_match_callback` receives a `void *` context and two byte offsets
of type `size_t`. It runs synchronously on the calling thread in that thread's
current GIL state. A caller that releases the GIL must use a native callback
or attach a Python thread state before invoking Python APIs.

The current ABI attempts JIT when available. It can use interpreted matching
if host JIT support, compiled JIT code, or a JIT stack is unavailable. It
retries after supported JIT errors such as stack exhaustion. A leading
`(*NO_JIT)` directive explicitly selects interpreted execution and leaves
the host fallback warning available for the first JIT-seeking call.
Python wrapper settings for caching, threading, and matching limits govern
the Python API. The native table manages its own matching state and limits.

[Native C example](Native-C-Example) · [Performance and threading](Performance-and-Threading)
