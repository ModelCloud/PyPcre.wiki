# Flags and errors

Use `pcre.Flag` members in the option context documented for the call. Module matching helpers and `compile()` take compile flags. Bound lookup methods accept execution options in `options=`. Several native bit values have different meanings in the two contexts. For example, `Flag.CASELESS` changes compilation and `Flag.NOTEMPTY_ATSTART` changes a particular execution even though their numeric bits match.

## Wrapper flags

| `Flag` member | Effect |
| --- | --- |
| `NO_UTF` | Suppresses the wrapper's default UTF option for text. |
| `NO_UCP` | Suppresses the wrapper's default Unicode property option for text. |
| `JIT` | Explicitly requests JIT compilation. |
| `NO_JIT` | Selects interpreted matching for the pattern. |
| `THREADS` | Enables the pattern's threaded execution policy. |
| `NO_THREADS` | Disables `parallel_map()` on the pattern. Use ordinary lookups for sequential scans. |
| `COMPAT_UNICODE_ESCAPE` | Translates supported Python-style Unicode escapes into PCRE2 syntax. |

## Native compile options

Availability depends on the linked engine. The [PCRE2 pattern reference](https://www.pcre2.org/doc/pcre2pattern/) and [option reference](https://www.pcre2.org/doc/pcre2api/) describe the engine semantics.

| Options | Purpose |
| --- | --- |
| `ANCHORED`, `ENDANCHORED` | Require the match to start at the requested offset or end at the subject boundary. These also have match-time uses. |
| `CASELESS`, `MULTILINE`, `DOTALL` | Change case matching, line anchors, and dot matching. |
| `EXTENDED`, `EXTENDED_MORE` | Enable extended formatting and comments. |
| `UTF`, `UCP`, `NEVER_UTF`, `NEVER_UCP` | Enable or prohibit UTF processing and Unicode character properties. |
| `MATCH_INVALID_UTF`, `NEVER_BACKSLASH_C`, `NO_UTF_CHECK` | Select invalid-UTF handling or restrict byte-level matching. Prefer normal validation for application inputs. |
| `ALLOW_EMPTY_CLASS`, `ALT_EXTENDED_CLASS`, `LITERAL` | Enable empty classes, PCRE2 10.45+ extended classes, or literal compilation. |
| `ALT_BSUX`, `ALT_VERBNAMES` | Change escape handling in the pattern or verb names. |
| `DUPNAMES`, `NO_AUTO_CAPTURE`, `MATCH_UNSET_BACKREF` | Change capture or backreference rules. |
| `DOLLAR_ENDONLY`, `ALT_CIRCUMFLEX`, `FIRSTLINE` | Change the line-boundary or first-line behavior. |
| `UNGREEDY`, `NO_AUTO_POSSESS`, `NO_DOTSTAR_ANCHOR`, `NO_START_OPTIMIZE` | Change quantifier defaults or engine optimizations. |
| `AUTO_CALLOUT`, `USE_OFFSET_LIMIT` | Enable native callout insertion or offset-limit-aware compilation. |

## Native execution aliases

High-level bound matching supports common PCRE2 execution options such as `ANCHORED`, `ENDANCHORED`, `NOTBOL`, `NOTEOL`, `NOTEMPTY`, `NOTEMPTY_ATSTART`, and `NO_JIT_EXEC`. `PARTIAL_SOFT` and `PARTIAL_HARD` report engine partial matches as `PcreErrorPartial` on supported lookup methods. Full matching does not support partial mode.

`DFA_RESTART`, `DFA_SHORTEST`, `SUBSTITUTE_GLOBAL`, `SUBSTITUTE_EXTENDED`, `SUBSTITUTE_UNSET_EMPTY`, `SUBSTITUTE_UNKNOWN_UNSET`, `SUBSTITUTE_OVERFLOW_LENGTH`, `SUBSTITUTE_LITERAL`, `SUBSTITUTE_MATCHED`, `SUBSTITUTE_REPLACEMENT_ONLY`, `COPY_MATCHED_SUBJECT`, and `DISABLE_RECURSELOOP_CHECK` expose engine option bits. Their availability depends on the PCRE2 function and version. Python `sub()` and `subn()` take their own replacement format and count rather than an execution-options argument. [PCRE2 API options](https://www.pcre2.org/doc/pcre2api/)

## re aliases

| Module constants | Native behavior |
| --- | --- |
| `IGNORECASE`, `I` | `Flag.CASELESS` |
| `MULTILINE`, `M` | `Flag.MULTILINE` |
| `DOTALL`, `S` | `Flag.DOTALL` |
| `VERBOSE`, `X` | `Flag.EXTENDED` |
| `ASCII`, `A` | `Flag.NO_UCP` |
| `NOFLAG`, `UNICODE`, `U`, `TEMPLATE`, `T` | Zero-valued compatibility aliases. |

PyPcre accepts supported `re.RegexFlag` members from the standard library. `re.ASCII`, `re.LOCALE`, and `re.DEBUG` raise `ValueError` because the native API uses different controls. Use `pcre.ASCII` for ASCII character shorthands with text.

## Exceptions and error data

`PcreError` is the base exception for PCRE2 errors. `error` and `PatternError`
are aliases. An error from PCRE2 has a numeric `code` and a symbolic `macro`
when recognized. After importing `pcre`, `error_code` returns the
corresponding `PcreErrorCode` member when known. On current main it returns
`None` for an absent engine code. Use `getattr(exc, "error_code", None)` to
handle Python-side failures without an engine code on 0.8 as well.

A compile error's `offset` counts bytes in the pattern received by PCRE2. For a text pattern these are UTF-8 bytes. Unicode escape translation, when enabled, happens before compilation and may change the position of the reported error.

`ERRORS_BY_MACRO` maps PCRE2 macro strings to exception classes.
`ERRORS_BY_CODE` maps integer codes to lists of exception classes. Generated
`PcreError*` types and `PyError*` aliases are exported at package level.
Catch `PcreErrorDepthlimit` for `PCRE2_ERROR_DEPTHLIMIT` across releases.
On current main, `PcreErrorRecursionlimit` and `PyErrorRecursionlimit` alias
that same class. See the generated definitions in [pcre/error.py](https://github.com/ModelCloud/PyPcre/blob/main/pcre/error.py) and [pcre_ext/error.c](https://github.com/ModelCloud/PyPcre/blob/main/pcre_ext/error.c).

```python
import pcre

try:
    pcre.compile("(")
except pcre.PatternError as exc:
    assert exc.macro == "PCRE2_ERROR_MISSING_CLOSING_PARENTHESIS"
    assert exc.error_code == pcre.PcreErrorCode.MISSING_CLOSING_PARENTHESIS
    assert isinstance(exc, pcre.ERRORS_BY_MACRO[exc.macro])
else:
    raise AssertionError("expected a pattern compilation error")
```

```python
import pcre

try:
    pcre.compile("é(")
except pcre.PcreError as exc:
    assert exc.offset == 3
else:
    raise AssertionError("expected a pattern compilation error")

try:
    pcre.sub(r"(a)", r"\2", "a")
except pcre.PcreError as exc:
    assert getattr(exc, "error_code", None) is None
else:
    raise AssertionError("expected a replacement error")
```

Argument validation can raise ordinary Python exceptions such as `TypeError`, `ValueError`, `OverflowError`, or `IndexError`. A normal unsuccessful single-match lookup returns `None`.

[Python API reference](Python-API)
