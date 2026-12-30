# CathedralOS/Strings

Proof-checked, zero-allocation, SIMD-accelerated string operations and complete WHATWG Encoding Standard codecs for [Omega](https://github.com/CathedralOS/Omega).

## Design Principles

- **Zero OS reach (`reaches none`) and zero allocation:** Every module in `operations/`, `encodings/`, and `buffers/` operates on borrowed `@[u8]` slices and caller-provided `@mutable [u8]` buffers with zero `{system}` imports and zero `crashes? Trap` on public APIs. Freestanding kernels (`Cathedral`), UEFI, WebAssembly, and hosted applications consume the same package directly.
- **Complete WHATWG Encoding Standard parity (44 encodings):** Implements all 40 official WHATWG encodings (matching Rust's `encoding_rs`), plus true `Latin1` (ISO-8859-1), IBM PC `CP437`, `UTF-32LE`, and `UTF-32BE`, backed by official WHATWG `indexes.json` tables and a 238-label WHATWG `encoding_for_label` registry.
- **Default portable SIMD everywhere applicable:** Hot scan, search, ASCII case transforms, UTF-8 validation/counting, UTF-16 ASCII widen/narrow, and ASCII runs across all single-byte and CJK transcoders automatically dispatch to 256-bit AVX2 (`u8x32` via `|x86|::cpu_supports(Feature::Avx2)`) with a 128-bit portable SIMD (`u8x16` on SSE2, NEON, and WASM128) and scalar tail.
- **Zero-cost nominal encoding domains:** All 44 encodings have distinct zero-cost nominal domains (`@[u8] in Utf8`, `EncodedBytes in Utf16Le`, `ShiftJis`, `Gb18030`, `Big5`, `Windows1252`, etc.) so incompatible encodings cannot be mixed at compile time.
- **Raw byte primitives stay in `{omega}/language/core`:** `Strings` builds directly on `{omega}/language/core/collections/slice.omg` and `{hardware}/simd/` rather than duplicating core primitives.

## Package Layout

```text
Strings/
├── build.omg
├── operations/                           # Text & byte operations (default SIMD-accelerated)
│   ├── simd_scan.omg                     # AVX2 (u8x32) + 128-bit (u8x16) ASCII/byte/UTF-8/case engine
│   ├── search.omg                        # Dual-endpoint SIMD find_bytes, find_last_byte, split_once_*
│   ├── integer.omg                       # Strict overflow-checked parse/format (u64, i64, hex, radix 2..36)
│   └── unicode.omg                       # Case folding, UAX #29 grapheme clusters, Latin-1 NFC/NFD
├── encodings/                            # Complete WHATWG Encoding Standard + extended codecs
│   ├── domains.omg                       # All 44 nominal encoding domains, EncodingId, BOM detection
│   ├── ascii.omg                         # ASCII predicates, SIMD case transforms & ignore-case compare, trim
│   ├── registry.omg                      # Official WHATWG 238-label lookup & unified 44-encoding dispatch
│   ├── unicode/
│   │   ├── utf8.omg                      # SIMD validate_utf8 / count_utf8_scalars, scalar decode/encode, boundaries
│   │   ├── utf16.omg                     # SIMD ASCII widen/narrow + surrogate-pair UTF-16LE / UTF-16BE
│   │   └── utf32.omg                     # UTF-32LE / UTF-32BE validation and UTF-8 transcoding
│   ├── single_byte/                      # All 27 WHATWG single-byte tables + ISO-8859-8-I, Latin-1, CP437
│   │   ├── engine.omg                    # Shared SIMD ASCII-run validator & bidirectional table transcoder
│   │   ├── latin1.omg                    # ISO-8859-1 (strict 1:1 U+0000..=U+00FF)
│   │   ├── cp437.omg                     # IBM PC Code Page 437
│   │   ├── ibm866.omg                    # DOS Cyrillic
│   │   ├── iso8859_{2..8,8_i,10,13..16}.omg
│   │   ├── koi8_r.omg, koi8_u.omg        # Russian / Ukrainian KOI8
│   │   ├── macintosh.omg, x_mac_cyrillic.omg
│   │   └── windows874.omg, windows1250.omg .. windows1258.omg (incl. `web_windows1252_to_utf8`)
│   ├── cjk/                              # All 7 WHATWG multi-byte & stateful CJK encodings
│   │   ├── shift_jis.omg                 # Shift_JIS (JIS X 0208 + EUDC + half-width Katakana)
│   │   ├── euc_jp.omg                    # EUC-JP (JIS X 0208 + 0x8E Katakana + 0x8F JIS X 0212)
│   │   ├── iso_2022_jp.omg               # Stateful 7-bit ISO-2022-JP (ASCII / Roman / Katakana / JIS X 0208)
│   │   ├── gbk.omg                       # GBK (1/2-byte Simplified Chinese + 0x80 Euro)
│   │   ├── gb18030.omg                   # GB18030 (full lossless 1/2/4-byte Unicode coverage)
│   │   ├── big5.omg                      # Big5 (incl. Plane 2 & WHATWG 2-scalar sequences)
│   │   ├── euc_kr.omg                    # EUC-KR / Unified Hangul Code
│   │   └── tables/                       # Packed .rodata WHATWG index blobs (jis0208, jis0212, gb18030, big5, euc_kr)
│   └── misc/
│       ├── x_user_defined.omg            # WHATWG x-user-defined (0x80..=0xFF <-> U+F780..=U+F7FF)
│       └── replacement.omg               # WHATWG replacement security sentinel encoding
├── buffers/                              # Caller-backed zero-allocation builders
│   ├── writer.omg                        # Sticky-overflow BufferCursor over caller-owned @mutable [u8]
│   └── builder.omg                       # Valid-UTF-8-preserving Utf8Builder over caller-owned @mutable [u8]
└── tests/
    ├── encodings_test.omg
    ├── operations_test.omg
    ├── buffers_test.omg
    └── whatwg_and_simd_test.omg          # SIMD boundary sweeps, all 44 encodings, WHATWG registry tests
```

## Quick Examples

### WHATWG Label Lookup & Transcoding

```omega
use {strings}/encodings/domains.omg as encoding_domains;
use {strings}/encodings/registry.omg as encoding_registry;

machine decode_charset(
    charset_label: @[u8],
    raw_bytes: @[u8],
    output_buffer: @mutable [u8]
) -> |encoding_domains|::TranscodeResult
    reaches none
{
    let lookup: |encoding_registry|::EncodingLookup = |encoding_registry|::encoding_for_label(charset_label);
    transition lookup {
        |encoding_registry|::EncodingLookup::Found { encoding } ->
            |encoding_registry|::decode_to_utf8_by_encoding(
                encoding,
                raw_bytes,
                |encoding_domains|::TranscodeMode::Lossy,
                output_buffer
            ),
        |encoding_registry|::EncodingLookup::Unknown ->
            |encoding_domains|::TranscodeResult::InvalidInput { byte_offset: 0u64 }
    }
}
```

### Direct Typed Codec & SIMD Search

```omega
use {strings}/encodings/cjk/shift_jis.omg as shift_jis;
use {strings}/encodings/domains.omg as encoding_domains;
use {strings}/operations/search.omg as search_ops;

machine find_title_separator(
    utf8_line: @[u8]
) -> u64
    reaches none
{
    |search_ops|::find_bytes(utf8_line, "::", 0u64)
}
```

## Verification

Run the full Psi-vs-native comparison suite and cross-target freestanding checks:

```bash
omega build --compare-tests build.omg
omega --check --target linux_arm64 build.omg
omega --check --target wasm32_freestanding build.omg
```
