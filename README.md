# CathedralOS/Strings

Proof-checked, zero-allocation, SIMD-accelerated string operations, full Unicode 18.0.0 UCD algorithms, streaming transcoding, and complete WHATWG Encoding Standard codecs for [Omega](https://github.com/CathedralOS/Omega).

## Design Principles

- **Zero OS reach (`reaches none`) and zero allocation:** Every library module in `operations/`, `encodings/`, and `buffers/` operates on borrowed `@[u8]` slices and caller-provided `@mutable [u8]` buffers with zero `{system}` imports, zero `Unsafe`, and zero `crashes? Trap` on public APIs. Freestanding kernels (`Cathedral`), UEFI, WebAssembly (`wasm32_freestanding`), and hosted applications consume the same package directly.
- **100% WHATWG Encoding Standard conformance (44 encodings):** Implements all 40 official WHATWG encodings (matching Rust's `encoding_rs`), plus true `Latin1` (ISO-8859-1), IBM PC `CP437`, `UTF-32LE`, and `UTF-32BE`, backed by official WHATWG `indexes.json` tables and a 238-label WHATWG `encoding_for_label` registry. Verified exhaustively against **100% of all 34 official WHATWG index tables** (91,357 pointer entries), all 1,112,045 lossless GB18030 Unicode scalars, and WPT `encoding/` malformed-sequence & ASCII-prepend recovery vectors.
  - **Windows-1252 strict vs. WHATWG web semantics:** `encodings/single_byte/windows1252.omg` exposes both strict code-page `windows1252_to_utf8` (rejecting undefined `0x81/0x8D/0x8F/0x90/0x9D`) and WHATWG-total `web_windows1252_to_utf8` (mapping them to `U+0081..=U+009D`). `encodings/registry.omg` and `encodings/stream.omg` follow the WHATWG Encoding Standard for `EncodingId::Windows1252`.
- **Zero-allocation chunked streaming (`encodings/stream.omg`):** `StreamDecoder` and `StreamEncoder` are `[copy]`, zero-allocation state machines supporting all 44 encodings with bounded pending buffers, SIMD ASCII bulk fast paths, and byte-for-byte identity against one-shot codecs down to 1-byte input/output chunks.
- **Full official Unicode 18.0.0 UCD (`operations/unicode.omg` + `operations/ucd/`):** Packed `.rodata` tables generated directly from official Unicode 18.0.0 UCD data:
  - Full-plane simple + common case folding (`CaseFolding.txt` status `C` + `S`).
  - Full UAX #29 Extended Grapheme Clusters (`Extended_Pictographic`, `Prepend`, `Regional_Indicator`, and Unicode 18.0.0 GB9c `InCB` Indic Conjunct Break) — **853 / 853 (100%)** official `GraphemeBreakTest.txt` cases verified.
  - UAX #31 `ID_Start` and `ID_Continue` in one allocation-free scalar lookup. See [identifier properties](#identifier-properties).
  - Full UAX #15 Canonical Decomposition (`normalize_nfd`) and Canonical Composition (`normalize_nfc`) with CCC ordering, Hangul algorithmic (de)composition, and `CompositionExclusions` in caller-owned buffers — **20,171 / 20,171 (201,710 NFC/NFD assertions, 100%)** official `NormalizationTest.txt` verified.
- **`simdutf`-grade portable SIMD hot paths:** Keiser-Lemire SIMD multi-byte UTF-8 validation (`validate_utf8`) and single-pass fused scalar counting (`count_utf8_scalars`), AVX2/SSSE3 UTF-16 & UTF-32 ASCII widen/narrow, and AVX2/128-bit ASCII scanning, search, and branchless case transforms — all guarded by `|x86|::cpu_supports` with zero traps across `x86_64`, `arm64` NEON, and `wasm32` SIMD128.
- **Zero-cost nominal encoding domains & stable wire IDs:** All 44 encodings have distinct zero-cost nominal domains (`@[u8] in Utf8`, `EncodedBytes in Utf16Le`, `ShiftJis`, `Gb18030`, `Big5`, `Windows1252`, etc.), and public wire-facing enums/structs carry stable `#1..#N` wire schema markers.
- **Raw byte primitives stay in `{omega}/language/core`:** `Strings` builds directly on `{omega}/language/core/collections/slice.omg` and `{hardware}/simd/` rather than duplicating core primitives.

## Package Layout

```text
Strings/
├── build.omg                             # Pure reaches-none library package & registered test suites
├── bench_build.omg                       # Optional hosted native throughput benchmark build plan
├── benchmarks/
│   └── bench.omg                         # Native throughput benchmark suite (windows_x86_64 / hosted)
├── operations/                           # Text & byte operations (default SIMD-accelerated)
│   ├── simd_scan.omg                     # AVX2 (u8x32) + 128-bit (u8x16) ASCII/byte/UTF-8/case engine
│   ├── search.omg                        # Dual-endpoint SIMD find_bytes, find_last_byte, split_once_*
│   ├── integer.omg                       # Strict overflow-checked parse/format (u64, i64, hex, radix 2..36)
│   ├── unicode.omg                       # Unicode 18.0.0 case folding, UAX #29 graphemes, UAX #15 NFC/NFD
│   └── ucd/                              # Packed .rodata Unicode 18.0.0 UCD tables
│       ├── case_folding.omg              # CaseFolding.txt (C + S) across all planes
│       ├── grapheme.omg                  # GraphemeBreakProperty + Extended_Pictographic + InCB
│       ├── alias_data.omg                # Unicode category and script spellings
│       ├── aliases.omg                   # Exact property value alias lookup
│       ├── identifier_data.omg           # Shared property pages and directory
│       ├── identifiers.omg               # UAX #31 ID_Start and ID_Continue
│       ├── UNICODE-LICENSE.txt           # Unicode data license
│       └── normalization.omg             # CCC + flattened canonical decompositions + composition pairs
├── encodings/                            # Complete WHATWG Encoding Standard + extended codecs
│   ├── domains.omg                       # All 44 nominal encoding domains, EncodingId (#1..#44), BOM detection
│   ├── ascii.omg                         # ASCII predicates, SIMD case transforms & ignore-case compare, trim
│   ├── registry.omg                      # Official WHATWG 238-label lookup & unified 44-encoding dispatch
│   ├── stream.omg                        # Zero-alloc [copy] StreamDecoder & StreamEncoder for all 44 encodings
│   ├── unicode/
│   │   ├── utf8.omg                      # Keiser-Lemire SIMD validate_utf8, fused count_utf8_scalars, scalar codec
│   │   ├── utf16.omg                     # AVX2/SSSE3 SIMD ASCII widen/narrow + surrogate-pair UTF-16LE / UTF-16BE
│   │   └── utf32.omg                     # AVX2/128-bit SIMD ASCII widen/narrow UTF-32LE / UTF-32BE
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
│   │   ├── gbk.omg                       # GBK (WHATWG GB18030 decoder + 1/2-byte GBK encoder)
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
    ├── whatwg_and_simd_test.omg          # SIMD boundary sweeps, Keiser-Lemire UTF-8, UTF-16/32, all 44 encodings
    ├── whatwg_conformance_test.omg       # WPT malformed-sequence vectors & 27-table FNV-64 checksum
    ├── stream_test.omg                   # 1B/3B/7B streaming equivalence vs one-shot codecs
    └── unicode_ucd_test.omg              # Unicode 18.0.0 case folding, GB9c graphemes, NFC/NFD normalization
```

## Native Throughput Benchmarks (`windows_x86_64`)

Measured on `windows_x86_64` with `omega build --build-dir target/bench bench_build.omg && ./target/bench/strings_bench.exe` over 64 KB–128 KB L2-resident buffers:

| Workload | Native Throughput (`windows_x86_64`) | Notes |
| --- | ---: | --- |
| `ascii_is_ascii` (AVX2 32B) | **21.4 – 22.3 GB/s** | 32B `vpmovmskb` loop |
| `find_byte_simd` (AVX2 32B) | **19.3 – 20.1 GB/s** | 32B `vpcmpeqb` + `vpmovmskb` |
| `utf32_le_to_utf8` ASCII (AVX2 64B→16B) | **11.2 – 11.6 GB/s** | `vpshufb` + 16B SIMD store |
| `validate_utf8` ASCII (Keiser-Lemire AVX2) | **10.6 – 10.8 GB/s** | 32B ASCII fast-path with carry check |
| `utf8_to_utf16_le` ASCII (AVX2 32B→64B) | **4.3 – 5.5 GB/s** | `vpunpcklbw`/`vpunpckhbw` + two 32B stores |
| `validate_utf8` dense 3B CJK (Keiser-Lemire AVX2) | **0.9 – 4.4 GB/s** | **10× – 19× faster** than pure scalar (90–232 MB/s) |
| `count_utf8_scalars` dense 3B CJK (fused single-pass) | **1.0 – 4.4 GB/s** | Single pass — zero overhead over `validate_utf8` |
| `utf16_le_to_utf8` ASCII (AVX2 32B→16B) | **1.7 – 2.6 GB/s** | `vpshufb` + `vpunpcklqdq` + 16B store |
| `to_ascii_lower_bytes` (AVX2 32B) | **0.95 – 1.55 GB/s** | Branchless 5-instruction `vpminub`/`vpmaxub` range mask |
| `latin1_to_utf8` ASCII (SIMD) | **1.1 – 10.9 GB/s** | SIMD ASCII-run copy |
| `stream_decode` UTF-8 ASCII (4 KB chunks) | **472 – 559 MB/s** | Zero-alloc `StreamDecoder` bulk ASCII path |

## Quick Examples

### Zero-Allocation Streaming Decode (`encodings/stream.omg`)

```omega
use {strings}/encodings/domains.omg as encoding_domains;
use {strings}/encodings/stream.omg as stream_codec;

machine decode_next_chunk(
    decoder: @mutable |stream_codec|::StreamDecoder,
    chunk_bytes: @[u8],
    is_last: bool8,
    utf8_out: @mutable [u8]
) -> |stream_codec|::StreamStep
    reaches none
{
    |stream_codec|::decode_chunk(
        decoder,
        chunk_bytes,
        is_last,
        |encoding_domains|::TranscodeMode::Lossy,
        utf8_out
    )
}
```

### Identifier properties

Use [`identifiers::lookup`](operations/ucd/identifiers.omg) to inspect both
Unicode 18.0.0 properties for one scalar. `start` means `ID_Start` and
`continuation` means `ID_Continue`. Every start also continues an identifier.
Surrogates and values above U+10FFFF have neither property. Callers choose
their language additions. For example ECMAScript also permits `$` and `_`
at the start. This operation performs no normalization or `XID_*` mapping.

```omega
use {strings}/operations/ucd/identifiers.omg;

machine starts_word(
    scalar: u32
) -> bool8
    reaches none
{
    let properties: |identifiers|::Properties = |identifiers|::lookup(scalar);
    properties.start
}
```

The ASCII path uses direct comparisons. A 4,352-byte directory indexes
132 distinct pages of 64 bytes each for the full range. Each code point
occupies two bits within its page. The [generator](tools/generate_identifiers.py)
verifies the SHA-256 of the original file, checks all 1,114,112 lookups
against its ranges and compares the generated source with the checked-in
table. Run with Python 3.10 or newer. The build itself uses the checked-in
table offline. See the [Unicode license](operations/ucd/UNICODE-LICENSE.txt).

```sh
mkdir -p build
curl -fL https://www.unicode.org/Public/18.0.0/ucd/DerivedCoreProperties.txt -o build/DerivedCoreProperties.txt
python3 tools/generate_identifiers.py --check build/DerivedCoreProperties.txt
omega build --compare-tests --group UnicodeUcdTests::run build.omg
```

### Exact property value aliases

Use [aliases.omg](operations/ucd/aliases.omg) to check a UTF-8 name
against Unicode 18.0.0 property values without allocating. The functions
take a borrowed byte slice and return `bool8`.

- `general_category` recognizes 80 spellings for 38 categories, including
  `Lu`, `Uppercase_Letter` and aliases such as `digit`.
- `script` recognizes 351 spellings for 179 Script values, including
  `Latn`, `Latin` and `Qaai`. Script_Extensions uses the same names.

Matching is exact. Case changes, inserted spaces and replacement of an
underscore with a hyphen change the input. The caller decides which
property names are legal in its grammar. These functions only check
value names. They do not determine the properties of a code point.

The [generator](tools/generate_aliases.py) checks the source digest
and unpacks every directory entry to verify the complete set. Each
directory indexes length-prefixed spellings by their first ASCII byte.
The tables build offline under the [Unicode license](operations/ucd/UNICODE-LICENSE.txt).

```sh
mkdir -p build
curl -fL https://www.unicode.org/Public/18.0.0/ucd/PropertyValueAliases.txt -o build/PropertyValueAliases.txt
python3 tools/generate_aliases.py --check build/PropertyValueAliases.txt
omega build --compare-tests --group UnicodeUcdTests::run build.omg
```

### Unicode 18.0.0 Normalization & Grapheme Stepping (`operations/unicode.omg`)

```omega
use {strings}/operations/unicode.omg as unicode_ops;

machine normalize_identifier(
    input_utf8: @[u8],
    output_buffer: @mutable [u8]
) -> |unicode_ops|::NormalizeResult
    reaches none
{
    |unicode_ops|::normalize_nfc(input_utf8, output_buffer)
}
```

### WHATWG Label Lookup & Transcoding (`encodings/registry.omg`)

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

## Verification

Run the full Psi-vs-native comparison suite, cross-target freestanding checks, and native benchmark:

```bash
omega build --compare-tests build.omg
omega --check --target linux_arm64 build.omg
omega --check --target wasm32_freestanding build.omg
omega build --build-dir target/bench bench_build.omg && ./target/bench/strings_bench
```
