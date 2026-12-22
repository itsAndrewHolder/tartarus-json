# tartarus-json (`t_json`)

> **Moved.** This code moved to [Tartarus](https://github.com/itsAndrewHolder/Tartarus), folder `core/t_json`. This repository gets no more updates.

A freestanding, zero-allocation ISO C89 zero-copy RFC 8259 JSON tokenizer and bounded string escaper — verified end-to-end by **[Tartarus](https://github.com/itsAndrewHolder/Tartarus)** (Tier 0 `portable`, MISRA C:2025 zero deviations).

## Features

- **Freestanding, pure, zero-allocation Tier 0 ISO C89:** no `<string.h>`, `<stdlib.h>`, heap allocation, recursion, or user function-like macros (`env=freestanding`, `concurrency=pure`, `memory=no_alloc`, `compliance=portable`).
- **Single-pass zero-copy streaming tokenizer (`t_json_parse`):**
  - Emits flat pre-order tokens (`T_JSON_OBJECT`, `T_JSON_ARRAY`, `T_JSON_STRING`, `T_JSON_PRIMITIVE`) with `[start, end)` offsets, child counts (`size`), and `parent` indices (`T_JSON_NONE` at top level).
  - Full RFC 8259 grammar validation, strict UTF-8 decoding, surrogate-pair validation on `\uXXXX` escapes, and a 64-level container depth cap (`T_JSON_MAX_DEPTH = 64`).
  - Dry-run count mode (`tokens == NULL, max_tokens == 0`), resumable incremental streaming (`T_JSON_ERR_PART`), and resumable storage growth (`T_JSON_ERR_NOMEM`).
- **Bounded RFC 8259 string escaper (`t_json_escape_str`):** validates well-formed UTF-8, escapes `"`, `\`, `\b`, `\f`, `\n`, `\r`, `\t`, and control bytes `< 0x20` (`\u00xx`), supports size queries (`dst == NULL, dst_cap == 0`), and reports exact escaped length `*out_len` on both `T_JSON_OK` and `T_JSON_ERR_CAPACITY` without partial writes.
- **Polyglot C89 / C++ header:** [`t_json.h`](t_json.h) compiles as `-std=c89 -pedantic-errors` and links into C++ (C++98 through C++26).

## API

```c
#include "t_json.h"

t_json_status_t t_json_init(t_json_parser_t *p);
t_json_status_t t_json_parse(t_json_parser_t *p,
                             const t_u8 *buf,
                             t_u32 len,
                             t_json_tok_t *tokens,
                             t_u32 max_tokens,
                             t_u32 *out_count);
t_json_status_t t_json_escape_str(const t_u8 *src,
                                  t_u32 src_len,
                                  t_u8 *dst,
                                  t_u32 dst_cap,
                                  t_u32 *out_len);
```

Status enum `t_json_status_t`: `T_JSON_OK`, `T_JSON_ERR_ARG`, `T_JSON_ERR_NOMEM`, `T_JSON_ERR_INVAL`, `T_JSON_ERR_PART`, `T_JSON_ERR_DEPTH`, `T_JSON_ERR_CAPACITY`.

## Performance & Verification

Measured single-threaded on x86-64 (AMD Ryzen 7 7840U, GCC `-O3`, full RFC 8259 + UTF-8 + surrogate checks + `t_assert` active in every build; full details in [`BENCH.md`](BENCH.md)):
- **Throughput:** `2,692 MiB/s` (long strings), `1,698 MiB/s` (mixed lock/report JSON with UTF-8), `1,171 MiB/s` (small objects), `714 MiB/s` (numbers), and `474 MiB/s` (60-level deep nesting).
- **Conformance:** 50,403 JSON documents (seeds, fixed-seed mutants, nesting sweeps 1–80) and 85,792 escaper inputs verified against RFC 8259 / Python `json` with zero discrepancies, plus byte-by-byte streaming and `T_JSON_ERR_NOMEM` resumption checks.
- **Tartarus Tier 0 verification:** Layer 0 SHA-256 contract lock, Layer 1 (GCC `-fanalyzer`, Clang 20, Clang-Tidy, Cppcheck MISRA C:2025, `tartarus-lint`), Layer 2 (16-bit DOS on FreeDOS QEMU), Layer 3 (32-bit big-endian SPARC LEON3 + glibc), Layer 4 (ASan/LSan/UBSan/MSan/TySan, musl, Windows LLP64, `100%` fn / `>= 85%` line coverage, cross-arch differential execution), and Layer 5 (CBMC bounded model checking, `--unwind 70`).

Reproduce verification:

```bash
TARTARUS_FORMAL_TIMEOUT=120 tartarus check . --phase verify --json
```

## License

Dual-licensed under **MIT OR Apache-2.0**, at your option — see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
