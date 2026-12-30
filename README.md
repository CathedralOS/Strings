# CathedralOS Strings

Zero-allocation, proof-checked string, encoding, and Unicode library for Omega (`CathedralOS/Strings`).

Layers 1, 2, and 3 are **100% `reaches none`**, depend solely on `{omega}/language/core/...` with **zero `{system}` imports**, use caller-provided `@mutable [u8]` buffers, and run identically across freestanding kernels (`Cathedral`), UEFI, WebAssembly, and hosted targets.

## Architecture

| Layer | Modules | Dependencies | Guarantees |
| --- | --- | --- | --- |
| **Layer 1** (Zero-alloc, zero-table) | `ascii.omg`, `search.omg`, `integer.omg`, `writer.omg`, `utf8.omg` | `{omega}/language/core/...` only | `reaches none`, no heap allocation, explicit `terminates by` ranking, exact bounds proofs |
| **Layer 2** (Table-driven encodings & Unicode) | `encoding/domains.omg`, `encoding/utf16.omg`, `encoding/utf32.omg`, `encoding/single_byte.omg`, `encoding/japanese.omg`, `encoding/jis0208_tables.omg`, `unicode.omg` | Layer 1 + `{omega}/language/core/...` | `reaches none`, caller-buffered transcoding (`Strict` & `Lossy`), zero-cost nominal encoding domains, full JIS X 0208 (6,879 characters) |
| **Layer 3** (Caller-backed builder) | `builder.omg` | Layer 1 + `encoding/domains.omg` | `reaches none`, maintains valid UTF-8 across every append, sticky overflow tracking |

## Zero-Cost Encoding Domains

`encoding/domains.omg` attaches static encoding identities with zero runtime tag or storage overhead so incompatible encodings cannot be mixed at compile time:

- `[u8]::Utf8` — verified by the compiler's `valid_utf8(@self[..])` byte observation predicate (`@[u8] in Utf8`).
- `EncodedBytes<'backing>` — single-field `[copy]` borrowed slice view carrying nominal domains:
  - `EncodedBytes::Utf16Le`, `EncodedBytes::Utf16Be`
  - `EncodedBytes::Utf32Le`, `EncodedBytes::Utf32Be`
  - `EncodedBytes::Latin1`, `EncodedBytes::Windows1252`, `EncodedBytes::Cp437`
  - `EncodedBytes::ShiftJis`, `EncodedBytes::EucJp`

Each multi-byte or restricted encoding provides `validate_*` and `admit_*` machines that check the byte sequence before issuing its domain-qualified view, alongside `*_as_bytes` helpers to strip the domain explicitly.

## Module Reference

### Layer 1
- **`ascii.omg`**: `is_ascii_digit`, `is_ascii_hex_digit`, `is_ascii_alpha`, `is_ascii_alphanumeric`, `is_ascii_whitespace`, `to_ascii_lower`, `to_ascii_upper`, `ascii_equal_ignore_case`, `trim_ascii_start`, `trim_ascii_end`, `trim_ascii`.
- **`search.omg`**: `SplitBytes<'backing>`, `find_bytes`, `find_last_byte`, `split_once_byte`, `split_once_bytes`.
- **`integer.omg`**: `ParseUnsignedResult`, `ParseSignedResult`, `FormatResult`, `parse_u64`, `parse_i64`, `parse_u64_hex`, `parse_u64_radix`, `format_u64`, `format_i64`, `format_u64_hex`, `format_u64_hex_padded`.
- **`writer.omg`**: `BufferCursor`, `cursor_new`, `cursor_written`, `write_byte`, `write_bytes`, `write_u64`, `write_i64`, `write_hex`, `write_hex_padded`.
- **`utf8.omg`**: `DecodeScalarResult`, `EncodeScalarResult`, `UNICODE_REPLACEMENT_SCALAR`, `UNICODE_MAXIMUM_SCALAR`, `is_valid_unicode_scalar`, `utf8_encoded_length`, `utf8_sequence_length`, `is_utf8_char_boundary`, `floor_utf8_boundary`, `prev_utf8_boundary`, `decode_utf8_scalar`, `encode_utf8_scalar`, `format_utf8_scalar`, `validate_utf8`, `count_utf8_scalars`.

### Layer 2
- **`encoding/domains.omg`**: Encoding domains (`Utf8`, `Utf16Le`, `Utf16Be`, `Utf32Le`, `Utf32Be`, `Latin1`, `Windows1252`, `Cp437`, `ShiftJis`, `EucJp`), `EncodedBytes<'backing>`, `Admitted*<'backing>`, `BomKind`, `BomDetection`, `detect_bom`, `TranscodeMode` (`Strict` / `Lossy`), `TranscodeResult`.
- **`encoding/utf16.omg`**: `validate_utf16_le`, `validate_utf16_be`, `admit_utf16_le`, `admit_utf16_be`, `utf16_le_to_utf8`, `utf16_be_to_utf8`, `utf8_to_utf16_le`, `utf8_to_utf16_be`.
- **`encoding/utf32.omg`**: `validate_utf32_le`, `validate_utf32_be`, `admit_utf32_le`, `admit_utf32_be`, `utf32_le_to_utf8`, `utf32_be_to_utf8`, `utf8_to_utf32_le`, `utf8_to_utf32_be`.
- **`encoding/single_byte.omg`**: `validate_latin1`, `latin1_to_utf8`, `utf8_to_latin1`, `validate_windows1252`, `admit_windows1252`, `windows1252_to_utf8`, `utf8_to_windows1252`, `validate_cp437`, `cp437_to_utf8`, `utf8_to_cp437`.
- **`encoding/japanese.omg`**: `validate_shift_jis`, `admit_shift_jis`, `shift_jis_to_utf8`, `utf8_to_shift_jis`, `validate_euc_jp`, `admit_euc_jp`, `euc_jp_to_utf8`, `utf8_to_euc_jp` (half-width Katakana + full 94x94 JIS X 0208 Level 1 & Level 2 tables in `encoding/jis0208_tables.omg`).
- **`unicode.omg`**: `fold_unicode_scalar`, `utf8_equal_ignore_case_basic`, `next_grapheme_boundary`, `prev_grapheme_boundary`, `CanonicalDecomposition`, `CanonicalComposition`, `decompose_latin1_scalar`, `compose_latin1_pair`.

### Layer 3
- **`builder.omg`**: `Utf8Builder`, `builder_new`, `builder_clear`, `builder_written`, `builder_as_utf8`, `builder_is_valid_utf8`, `push_utf8`, `push_checked_utf8`, `push_scalar`, `push_u64`, `push_i64`, `push_hex`, `push_hex_padded`.

## Usage Example

```omega
use {strings}/encoding/domains.omg as domains;
use {strings}/encoding/japanese.omg as japanese;
use {strings}/builder.omg as utf8_builder;

machine format_banner(
    shift_jis_title: @[u8],
    output_buffer: @mutable [u8]
) -> u64
    reaches none
{
    mutable decoded: [u8; 64];
    let result: |domains|::TranscodeResult = |japanese|::shift_jis_to_utf8(
        shift_jis_title,
        |domains|::TranscodeMode::Lossy,
        @mutable decoded[..]
    );
    let written_utf8: u64 = match result {
        |domains|::TranscodeResult::Ok { written_length, .. } -> written_length,
        _ -> 0u64
    };
    mutable builder: |utf8_builder|::Utf8Builder = |utf8_builder|::builder_new();
    let label: [u8; 7] = "Title: ";
    _ = |utf8_builder|::push_checked_utf8(output_buffer, @mutable builder, @label[..]);
    match written_utf8 <= 64u64 {
        true -> {
            _ = |utf8_builder|::push_checked_utf8(output_buffer, @mutable builder, @decoded[0u64..written_utf8]);
        },
        false -> {}
    };
    builder.length
}
```

## Testing

Run the full suite on the Psi interpreter:

```bash
omega run --tests build.omg
```

Compare Psi interpretation against compiled native executables:

```bash
omega build --compare-tests --build-dir /tmp/strings-test-build build.omg
```
