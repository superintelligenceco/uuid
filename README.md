# uuid (Blood)

[![BloodPkg](https://bloodpkg.org/badge/superintelligenceco/uuid.svg)](https://bloodpkg.org/pkg/superintelligenceco/uuid/)

High-performance, zero-allocation **UUID** (RFC 9562 v4 / v5 / v7 + `MonotonicV7`), **ULID** (Crockford Base32 + `MonotonicUlid`), and **NanoID** library written in pure **Blood**.

## Why `uuid`?

- **Sub-12ns zero-allocation parsing & formatting** — branchless 256-byte lookup tables for Hex and Crockford Base32 (`write_hyphenated`, `write_simple`, `parse_bytes`, `Ulid.write_into`, `Ulid.parse_bytes`), verified with Blood's `@budget(max_heap_allocs: 0)` in tests.
- **16-byte inline value types (`hi: u64, lo: u64`)** — big-endian layout so derived `std.Ord` matches exact canonical lexicographic and chronological ordering for UUIDv7 and ULID.
- **Effect-typed & deterministically testable** — parsing, formatting, and UUIDv5 are pure (zero `needs`); random and time constructors declare `needs { std.sys.Random }` / `needs { std.sys.Clock }`, letting tests inject `provide { std.sys.Clock.Fixed, std.sys.Random.Fixed }`.
- **Zero external dependencies**, `0` `blood lint` findings, property-tested with `std.Tape`.

## Benchmarks

Measured on Linux `aarch64` (4-core ARM, Blood `v0.0.19 -O3` via `blood bench --samples 25`, Python `3.9.25`, Bun `1.4.2`):

| Operation | `uuid` (Blood `-O3`) | Python 3.9 `uuid` | Bun 1.4.2 |
| --- | ---: | ---: | ---: |
| UUID parse (36-byte hyphenated, 0 alloc) | **11.1 ns** (~90M/s) | 1,736 ns (**156x slower**) | 4,363 ns (JS BigInt) |
| UUID format (zero-alloc `write_hyphenated`) | **6.7 ns** (~148M/s) | 1,401 ns (`str(u)`, **208x slower**) | 1,897 ns (JS string) |
| UUIDv5 (SHA-1 RFC 9562) | **139.9 ns** (~7.1M/s) | 5,191 ns (**37x slower**) | — |
| Monotonic UUIDv7 (`MonotonicV7.next_at`) | **4.3 ns** (~230M/s) | — | 307 ns (`Bun.randomUUIDv7`, w/ OS RNG+alloc) |
| ULID format (zero-alloc `write_bytes`) | **6.5 ns** (~153M/s) | — | — |
| ULID parse (`Ulid.parse_bytes`) | **9.1 ns** (~109M/s) | — | — |

Reproduce locally:

```sh
blood check && blood lint && blood test && blood bench --samples 25
```

## Installation

Add `uuid` directly from GitHub:

```sh
# Full library (UUIDv4/v7, ULID, NanoID + pure parse/format/v5):
blood pkg add github:superintelligenceco/uuid@v0.1.0 --caps=Clock --caps=Random

# Pure zero-capability mode (parse, format, UUIDv5, from_parts — zero OS permissions):
blood pkg add github:superintelligenceco/uuid@v0.1.0
```

## Quick Start

```blood
namespace app

pub fn main() needs { std.sys.Clock, std.sys.Random, std.sys.Stdio } fails { std.os.Errno, std.sys.IoError, uuid.ParseError } {
    // Time-ordered UUIDv7 & random UUIDv4
    let id7 = uuid.Uuid.v7()?
    let id4 = uuid.Uuid.v4()?

    // Deterministic UUIDv5 (RFC 9562 SHA-1)
    let dns = uuid.Uuid.v5(uuid.NS_DNS, "superintelligence.co")

    // Strictly monotonic UUIDv7 generator (even within the same millisecond)
    let gen = uuid.MonotonicV7.new()
    let a = gen.next()?
    let b = gen.next()?
    // a < b is guaranteed

    // Zero-allocation formatting into a stack buffer
    let buf: [u8; 36] = [0u8; 36]
    id7.write_hyphenated(mut buf)

    // Parse hyphenated (36B), compact (32B), {braced} (38B), or urn:uuid: (45B)
    let parsed = uuid.Uuid.parse(id7.to_str())?

    // ULID (Crockford Base32, 26 chars, zero-cost conversion to/from Uuid)
    let ulid = uuid.Ulid.new()?
    let nano = uuid.nanoid21()?

    std.sys.Stdio.write_out("v7=$id7 v4=$id4 v5=$dns ulid=$ulid nano=$nano eq=${parsed == id7}\n")?
}
```

## API Overview

| Type / Function | Description |
| --- | --- |
| `uuid.Uuid` | 16-byte inline RFC 9562 UUID (`Copy`, `Eq`, `Ord`, `Hash`, `Show`) |
| `Uuid.v4`, `Uuid.v4_from_parts` | Random UUIDv4 (`needs { std.sys.Random }`) |
| `Uuid.v5` | Deterministic SHA-1 UUIDv5 (`NS_DNS`, `NS_URL`, `NS_OID`, `NS_X500`) |
| `Uuid.v7`, `Uuid.v7_from_parts` | Time-ordered UUIDv7 (`needs { std.sys.Clock, std.sys.Random }`) |
| `Uuid.parse`, `Uuid.parse_bytes` | Zero-alloc parser accepting 36B hyphenated, 32B simple, 38B `{braced}`, 45B `urn:uuid:` |
| `Uuid.write_hyphenated`, `Uuid.write_simple` | Zero-alloc stack-buffer formatters |
| `Uuid.to_str`, `Uuid.to_simple_str` | String formatters |
| `uuid.MonotonicV7` | Strictly monotonic UUIDv7 generator (`next`, `next_at`) |
| `uuid.Ulid`, `uuid.MonotonicUlid` | 16-byte inline ULID with Crockford Base32 parse/format & overflow-checked monotonicity |
| `uuid.nanoid21`, `uuid.nanoid` | URL-safe 64-symbol NanoID (`needs { std.sys.Random }`) |

## License

MIT
