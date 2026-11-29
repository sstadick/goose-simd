# goose-simd

Compare 16 or 32 bytes at a time in [Goose](https://github.com/aardappel/goose),
combine the results as masks, find matching positions, expand packed nibbles,
and compute unsigned integer prefix sums and masked lane expansion.

**[Usage guide](https://sstadick.github.io/gooseverse/goose-simd/) · [API reference](https://sstadick.github.io/gooseverse/goose-simd/api/)** · [Releases](https://github.com/sstadick/goose-simd/releases)

**This is an experimental placeholder and will be replaced with a different
implementation.** Do not rely on stable types, layout, or API compatibility.

## Get started

Save this as `main.goose`. Goose downloads the package automatically:

```goose
import simd_bytes from "github.com/sstadick/goose-simd@main";

fn main() {
    let bytes = "abcdefghijklmnopqrstuvwxyz012345";
    let v = simd_bytes::load<simd_bytes::U8x32>(bytes);
    let matches = v.eq('a').bit_or(v.eq('z'));
    print(matches.first());    // 0
    print(matches.last());     // 25
    print(matches.to_bits());  // 33554433: bits 0 and 25
}
```

```sh
goose run main.goose
goose build main.goose -O2 -o demo
```

Use a Goose compiler with package `c_headers` support. No `--include` flag
or separate library build is needed. The example follows `main`; use a
commit instead for a reproducible dependency.

## Compare and combine

`U8x16` and `U8x32` are shorthand for `Vec<u8[16]>` and `Vec<u8[32]>`.
Choose the width in your code. Only these byte-vector types are supported.
Each byte position is called a *lane*.

Inside `main()`, with the import above:

```goose
let v = simd_bytes::load<simd_bytes::U8x16>("red,green;blue___");
let separators = v.eq(',').bit_or(v.eq(';'));
assert(separators.first() == 3);
assert(separators.last() == 9);
assert(separators.to_bits() == 520); // Bits 3 and 9.
assert(separators.bit_not().first() == 0);
assert(v.eq('?').first() == -1);
```

| Operation | Result |
| --- | --- |
| `load<V>(bytes)` | Read the first 16 or 32 bytes; input must be at least that long. Alignment is not required. |
| `splat<V>(byte)` | Fill all lanes with the same byte. |
| `v.eq(byte)` | A mask marking lanes equal to the byte. |
| `v.eq(w)` | A mask marking equal lanes in two vectors of the same width. |
| `m.bit_and(n)` | Lanes matched by both masks. |
| `m.bit_or(n)` | Lanes matched by either mask. |
| `m.bit_not()` | All lanes not matched by the mask. |
| `m.to_bits()` | A `u32` with one bit per matching lane; lane 0 is bit 0. |
| `m.first()`, `m.last()` | First or last matching lane, or -1 for no match. |

Combine masks of the same width. Create them through comparisons, not by
setting their fields: masks must contain only 0/255 lanes. Bits above the
vector width are zero in `to_bits()`.

For short byte comparisons, `load_u16`, `load_u32`, and `load_u64` read
unaligned integers with length checks. These use **native byte order**, so
they are not portable serialization functions.

## Search a whole slice

The package also provides simple searches that handle short inputs and tails:

```goose
assert(simd_bytes::find_byte("hello", 'l') == 2);
assert(simd_bytes::find_pair("hello", 'l', 'o') == 3);
assert(simd_bytes::find_byte("hello", '?') == -1);
```

For substring search, splitting, and other byte-string operations, use
[goose-bstr](https://github.com/sstadick/goose-bstr).

## Integer vectors and packed nibbles

Import `simd_bytes` from this package and `simd_bytes.simd_int` for the
`simd_int` namespace. These operations are new in v0.3.0.
`U16x8` provides wrapping addition, inclusive prefix sums, unsigned comparison,
selection, min/max, reductions and last-lane broadcast. `load_low_u16` extracts
the low halves of eight u32 values; `expand_u32` distributes consecutive values
into the set lanes of a 16-bit mask, filling other lanes with zero.

`simd_bytes::decode_nibbles(input, output, table, low_first)` maps packed 4-bit
indices through a 16-byte table. It supports both nibble orders, unaligned
buffers and odd output lengths, and rejects short inputs without writing.
Input/table/output must not overlap. See [executable examples](API.md).

Nibble decoding selects SSSE3, AVX2 or **AVX-512 F/BW/DQ/VL** once per call on
Clang/x86, or **NEON** on AArch64. It uses an overlapping last vector and a
scalar tail for short inputs. Masked expansion uses AVX-512 F or NEON where
available; other targets retain the scalar implementation. Integer-vector
operations inline into Goose `simd fn` loops. The standalone native headers
`include/goosimd_nibbles.h` and `include/goosimd_expand.h` also let native codec
kernels reuse those operations without Goose ABI types.

Local checks passed on Linux AVX2 and scalar/TinyCC. A Clang AArch64 build
passed the same tests under QEMU, including all 65,536 expansion masks.
The [v0.3.0 implementation CI run](https://github.com/sstadick/goose-simd/actions/runs/43238690415)
also passed on real **AVX-512 and ARM NEON** runners, including the shared
SIMD tests and all 34 documentation examples with TinyCC and Clang.
**Native ARM and AVX-512 performance is not measured.**
`GOOSIMD_SCALAR` selects explicit scalar fallback implementations;
`GS_SIMD=0` only disables Goose's function multiversioning, not the nibble
kernel's independent runtime dispatch.

## Choose a compiler and target

CI pins [Goose `1838de45b882`](https://github.com/aardappel/goose/commit/1838de45b8823cac6c3e02a431f0134012212d39)
(`goose v2026.4-86-g1838de4`, runtime `68cc5acec0ef`) for the TinyCC
and Clang checks below.

This compiler checks the code executed by `checkfree` callers, without requiring
callee annotations. The package's unannotated functions can be used from such
callers when all Goose bounds checks are proved away. Caller-created slices
still need their own bounds proofs (for example, `assert(bytes.len >= 1)` before
`bytes[1..]`). Load-length assertions remain active: `checkfree` permits assertions
and does not verify native C adapter internals.

Vector width and CPU instruction set are separate choices: a 32-byte vector
does not require an AVX2 CPU.

| Build | Behavior |
| --- | --- |
| `goose run` with TinyCC | Scalar fallback; no SIMD acceleration. |
| Native GCC | Uses the build target, normally SSE2 on x86-64. |
| Native Clang on x86 | Uses the build target in ordinary functions; Goose `simd fn` enables runtime selection. |

For runtime selection in your own algorithms, put the whole scan loop in
a `simd fn`. The included `find_byte` and `find_pair` use this approach.
Build with `goose build main.goose --cc clang -O2 -o demo` to use it.
GCC does not provide runtime selection for Goose's `simd fn`.

This complete example finds either separator, including in a short input or
the tail after the last full vector:

```goose
import simd_bytes from "github.com/sstadick/goose-simd@main";

simd fn find_separator(bytes: const u8[:]) -> i64 {
    var pos = 0;
    while pos <= bytes.len - 32 {
        let v = simd_bytes::load<simd_bytes::U8x32>(bytes[pos..]);
        let at = v.eq(',').bit_or(v.eq(';')).first();
        if at >= 0 { return pos + at; }
        pos += 32;
    }
    for i in pos..bytes.len {
        if bytes[i] == ',' || bytes[i] == ';' { return i; }
    }
    return -1;
}

fn main() {
    assert(find_separator("red,green") == 3);
    assert(find_separator("abcdefghijklmnopqrstuvwxyz012345;") == 32);
    assert(find_separator("no separators") == -1);
}
```

To require AVX2 at compile time, compile emitted C with `-mavx2`; the resulting
executable requires an AVX2 CPU. For example, on Linux x86-64:

```sh
goose --standalone -O2 -o demo.c main.goose
clang -O3 -march=native -DGS_SIMD=0 -mavx2 demo.c -o demo -lm -pthread -ldl
./demo
```

`-DGS_SIMD=0` disables runtime selection in this fixed-target build.
Clang's runtime AVX2 selection also checks FMA, BMI1/2, LZCNT, POPCNT, and
OS support. Windows is unverified; see the architecture checks above.

## Contributing

Tests require Python 3, Goose, and Clang:

```sh
python3 test/run.py --goose /path/to/goose --cc clang
# On an AVX2-capable machine:
python3 test/run.py --goose /path/to/goose --cc clang --avx2
# On supported hosts; wrong hardware is an error, not a successful skip:
python3 test/run.py --cc clang --require-isa neon
python3 test/run.py --cc clang --require-isa avx512
```

CI is configured for `ubuntu-24.04` and `ubuntu-24.04-arm`. The manual workflow
accepts a `runners` JSON array (for example `["your-avx512-runner-label"]`)
and `require_isa=avx512` for a suitably provisioned runner. No AVX-512 runner
is provisioned by this repository. See the [CI runs](https://github.com/sstadick/goose-simd/actions/workflows/ci.yml)
for hardware coverage; the test log reports the selected native ISA.

Edit API documentation in the source comments, not `API.md`. With
[goose-doc](https://github.com/sstadick/goose-doc/commit/f7292c9ee395596fa39eb709f90dc71ef124a0eb)
checked out at `../goose-doc`, run:

```sh
scripts/docs.sh
scripts/docs.sh --check
scripts/doctest.sh
scripts/doctest.sh --cc clang
```

Set `GOOSE_DOC=/path/to/goose-doc/main.goose` for another location. Every API
declaration needs an executable example; see the
[example conventions](https://github.com/sstadick/goose-doc#executable-examples).
CI checks the reference and runs examples and tests before publishing releases.

## Migration from goosimd

The repository is now [sstadick/goose-simd](https://github.com/sstadick/goose-simd).
Replace `import goosimd from "github.com/sstadick/goosimd@<ref>";` with
`import simd_bytes from "github.com/sstadick/goose-simd@<migration-or-later-ref>";`
and change `goosimd::` to `simd_bytes::`. The entry file is `simd_bytes.goose`.
Function and type names are unchanged; owned-struct UFCS remains supported.
Old release tags retain the old entry file and namespace, so do not use the
new import identifier with a pre-migration revision. No compatibility wrapper
is provided.

The namespace is `simd_bytes`, not `simd` (a reserved Goose keyword).

Dependencies below are exact coordinated migration commits. Until they are
merged/published, remote builds require those commits to be made available
(or local package source overrides). Existing release tags do not contain
the new namespaces. The documentation scripts use `GOOSE_DOC`, defaulting
to `../goose-doc/main.goose`.

- `goose-doc`: `f7292c9ee395596fa39eb709f90dc71ef124a0eb`

## License

MIT; see [LICENSE](LICENSE). The search examples draw on
[memchr](https://github.com/BurntSushi/memchr) by Andrew Gallant and contributors;
memchr-derived material uses its
[Unlicense option](https://docs.rs/crate/memchr/2.8.3/source/UNLICENSE).
