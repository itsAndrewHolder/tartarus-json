# tartarus-json (`t_json`)

A freestanding, zero-allocation ISO C89 streaming JSON tokenizer and bounded RFC 8259 string escaper—verified end-to-end by all **18 [Tartarus](https://github.com/itsAndrewHolder/Tartarus) v0.1.0 gates**.

`t_json` is derived from [`jsmn`](https://github.com/zserge/jsmn) (MIT, Serge A. Zaitsev; see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md)), rewritten for freestanding ISO C89 and Tartarus's gates. An earlier version of this README called it a clean-room implementation; that was wrong, and a real clean-room reimplementation is planned. It uses fixed-width 32-bit types, strict structural validation, parent links, resumable streaming (`PART`/`NOMEM`), and bounded symbolic formal verification (CBMC).

## Features

- **Freestanding, pure, zero-allocation ISO C89:** no `<string.h>`, `<stdlib.h>`, heap allocation, recursion, or user function-like macros.
- **Polyglot C89 / C++17 header:** [`t_json.h`](t_json.h) compiles as `-std=c89 -pedantic-errors` and links into C++17 via `extern "C"`.
- **Single-pass streaming tokenizer (`t_json_parse`):**
  - Emits flat pre-order tokens (`T_JSON_OBJECT`, `T_JSON_ARRAY`, `T_JSON_STRING`, `T_JSON_PRIMITIVE`) with `[start, end)` offsets, child counts (`size`), and `parent` indices.
  - Dry-run token counting (`tokens == NULL`), resumable incremental byte streaming (`T_JSON_ERR_PART` rollback), and resumable token buffer growth (`T_JSON_ERR_NOMEM` rollback).
  - Strict RFC 8259 key/value structure and `\uXXXX` escape validation.
- **Bounded RFC 8259 string escaper (`t_json_escape_str`):** escapes `"`, `\`, `\b`, `\f`, `\n`, `\r`, `\t`, and control bytes `< 0x20` (`\u00xx`) into a caller-owned buffer, guaranteeing `*out_len <= dst_cap`.

## API

```c
#include "t_json.h"

void   t_json_init(t_json_parser_t *p);
t_i32  t_json_parse(t_json_parser_t *p,
                    const t_u8 *buf,
                    t_u32 len,
                    t_json_tok_t *tokens,
                    t_u32 max_tokens);
t_bool t_json_escape_str(const t_u8 *src,
                         t_u32 src_len,
                         t_u8 *dst,
                         t_u32 dst_cap,
                         t_u32 *out_len);
```

`t_json_parse` returns the cumulative token count (`>= 0`) or one of `T_JSON_ERR_NOMEM`, `T_JSON_ERR_INVAL`, `T_JSON_ERR_PART`, `T_JSON_ERR_ARG`.

## Tartarus Verification (v0.1.0 — 18 / 18 gates)

Verified with **Tartarus v0.1.0** (`env=freestanding`, `concurrency=pure`, `memory=no_alloc`):

- **Layer 0:** SHA-256 contract lock, polyglot C89/C++17 header check, red-phase non-vacuity proof.
- **Layer 1:** GCC `-fanalyzer`, Clang 20, Clang-Tidy, Cppcheck MISRA, and the `tartarus-lint` AST checker.
- **Layer 2:** Open Watcom **16-bit real-mode DOS** on headless FreeDOS 1.4 (QEMU) with JPL canary guards.
- **Layer 3:** bare-metal **32-bit big-endian SPARC LEON3** (`-nostdlib`, SPARC V8 trap table).
- **Layer 4:** 64-bit Linux GCC/Clang (`O0`/`O2`), ASan/LSan/UBSan (with unsigned-integer-overflow), MSan, TySan, musl, Windows LLP64, and cross-architecture differential execution across 4 targets.
- **Layer 5:** CBMC bounded model checking (`--unwind 8 --unwinding-assertions`) over all bounded byte inputs.

Reproduce:

```bash
tartarus check . --phase verify --json
```

## Status & Upcoming v0.4.0 Clean-Room Sync

This standalone repository still holds the **v0.1.0 jsmn-derived** baseline — [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) applies to every line currently in this repository, and no clean-room claim applies to this snapshot. In the main [Tartarus](https://github.com/itsAndrewHolder/Tartarus) v0.4.0 branch (`m4`), the clean-room redo of `core/t_json` (CP 4.0c, specified from RFC 8259 / jsmn black-box behaviour, beating upstream `>= 1.00x`, with `THIRD-PARTY-NOTICES.md` removed there) is complete and awaiting sync into this repository. By v0.4.0 M5 (CP 5.9–5.12a), Tier 0 slices also move to a strictly preprocessor-free C89 surface keeping **only `#include` and one whole-file include guard per header** (zero function-like macros, zero conditional directives, zero user object-like `#define` constants; C++ consumption via export-generated `.hpp`).

## License

Dual-licensed under **MIT OR Apache-2.0**, at your option — see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
