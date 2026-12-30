# CathedralOS Strings

Zero-allocation, proof-checked string, encoding, and Unicode library for Omega (`CathedralOS/Strings`).

Every module in `encodings/`, `operations/`, and `buffers/` is **100% `reaches none`**, depends solely on `{omega}/language/core/...` with **zero `{system}` imports**, operates over caller-provided `@mutable [u8]` buffers, and runs identically across freestanding kernels (`Cathedral`), UEFI, WebAssembly, and hosted targets.

## Repository Layout

```text
build.omg
README.md
encodings/
  domains.omg          # nominal domains (Utf8, Utf16Le/Be, ...), BOM detection, TranscodeMode/Result
  ascii.omg            # ASCII classification, case ops, case-insensitive compare, trim
  utf8.omg             # UTF-8 validation, scalar encode/decode, char boundaries
  utf16.omg            # UTF-16LE / UTF-16BE validation & UTF-8 transcoding
  utf32.omg            # UTF-32LE / UTF-32BE validation & UTF-8 transcoding
  latin1.omg           # ISO-8859-1 validation & UTF-8 transcoding
  windows1252.omg      # Windows-1252 validation & UTF-8 transcoding
  cp437.omg            # IBM PC CP437 validation & UTF-8 transcoding
  shift_jis.omg        # Shift-JIS validation & UTF-8 transcoding
  euc_jp.omg           # EUC-JP validation & UTF-8 transcoding
  tables/
    jis0208.omg        # 94x94 JIS X 0208 forward/reverse lookup tables
operations/
  search.omg           # find_bytes, find_last_byte, split_once_byte, split_once_bytes
  integer.omg          # parse_u64/i64/hex/radix, format_u64/i64/hex/hex_padded
  unicode.omg          # case folding, UAX #29 grapheme boundaries, Latin-1 normalization
buffers/
  writer.omg           # BufferCursor over caller @mutable [u8]
  builder.omg          # Utf8Builder over caller @mutable [u8]
tests/
  encodings_test.omg
  operations_test.omg
  buffers_test.omg
```

Each legacy encoding lives in its own module so consumers only compile the codecs and lookup tables they actually import.

## Zero-Cost Encoding Domains

`encodings/domains.omg` attaches static encoding identities with zero runtime tag or storage overhead so incompatible encodings cannot be mixed at compile time:

- `[u8]::Utf8` — verified by the compiler's `valid_utf8(@self[..])` byte observation predicate (`@[u8] in Utf8`).
- `EncodedBytes<'backing>` — single-field `[copy]` borrowed slice view carrying nominal domains:
  - `EncodedBytes::Utf16Le`, `EncodedBytes::Utf16Be`
  - `EncodedBytes::Utf32Le`, `EncodedBytes::Utf32Be`
  - `EncodedBytes::Latin1`, `EncodedBytes::Windows1252`, `EncodedBytes::Cp437`
  - `EncodedBytes::ShiftJis`, `EncodedBytes::EucJp`

Each multi-byte or restricted encoding provides `validate_*` and `admit_*` machines that check the byte sequence before issuing its domain-qualified view, alongside `*_as_bytes` helpers to strip the domain explicitly.

## Module Reference

### `encodings/`
- **`encodings/domains.omg`**: Encoding domains (`Utf8`, `Utf16Le`, `Utf16Be`, `Utf32Le`, `Utf32Be`, `Latin1`, `Windows1252`, `Cp437`, `ShiftJis`, `EucJp`), `EncodedBytes<'backing>`, `Admitted*<'backing>`, `BomKind`, `BomDetection`, `detect_bom`, `TranscodeMode` (`Strict` / `Lossy`), `TranscodeResult`.
- **`encodings/ascii.omg`**: `is_ascii_digit`, `is_ascii_hex_digit`, `is_ascii_alpha`, `is_ascii_alphanumeric`, `is_ascii_whitespace`, `to_ascii_lower`, `to_ascii_upper`, `ascii_equal_ignore_case`, `trim_ascii_start`, `trim_ascii_end`, `trim_ascii`.
- **`encodings/utf8.omg`**: `DecodeScalarResult`, `EncodeScalarResult`, `UNICODE_REPLACEMENT_SCALAR`, `UNICODE_MAXIMUM_SCALAR`, `is_valid_unicode_scalar`, `utf8_encoded_length`, `utf8_sequence_length`, `is_utf8_char_boundary`, `floor_utf8_boundary`, `prev_utf8_boundary`, `decode_utf8_scalar`, `encode_utf8_scalar`, `format_utf8_scalar`, `validate_utf8`, `count_utf8_scalars`.
- **`encodings/utf16.omg`**: `validate_utf16_le`, `validate_utf16_be`, `admit_utf16_le`, `admit_utf16_be`, `utf16_le_to_utf8`, `utf16_be_to_utf8`, `utf8_to_utf16_le`, `utf8_to_utf16_be`.
- **`encodings/utf32.omg`**: `validate_utf32_le`, `validate_utf32_be`, `admit_utf32_le`, `admit_utf32_be`, `utf32_le_to_utf8`, `utf32_be_to_utf8`, `utf8_to_utf32_le`, `utf8_to_utf32_be`.
- **`encodings/latin1.omg`**: `validate_latin1`, `latin1_to_utf8`, `utf8_to_latin1`.
- **`encodings/windows1252.omg`**: `validate_windows1252`, `admit_windows1252`, `windows1252_to_utf8`, `utf8_to_windows1252`, `web_windows1252_to_utf8`.
  Use `web_windows1252_to_utf8(input_bytes, output_buffer)` for the
  [WHATWG Windows-1252 index](https://encoding.spec.whatwg.org/index-windows-1252.txt).
  Bytes 81, 8D, 8F, 90 and 9D in hexadecimal decode to the corresponding
  C1 controls. Every byte has a mapping and a successful result reports
  no replacements. Provide up to three output bytes per input byte.
  The ordinary code-page decoder retains its strict rejection and lossy
  replacement behavior for those five bytes.
- **`encodings/cp437.omg`**: `validate_cp437`, `cp437_to_utf8`, `utf8_to_cp437`.
- **`encodings/shift_jis.omg`**: `validate_shift_jis`, `admit_shift_jis`, `shift_jis_to_utf8`, `utf8_to_shift_jis`.
- **`encodings/euc_jp.omg`**: `validate_euc_jp`, `admit_euc_jp`, `euc_jp_to_utf8`, `utf8_to_euc_jp`.
- **`encodings/tables/jis0208.omg`**: Full 94×94 JIS X 0208 Level 1 & Level 2 forward/reverse tables shared by `shift_jis.omg` and `euc_jp.omg`.

### `operations/`
- **`operations/search.omg`**: `SplitBytes<'backing>`, `find_bytes`, `find_last_byte`, `split_once_byte`, `split_once_bytes`.
- **`operations/integer.omg`**: `ParseUnsignedResult`, `ParseSignedResult`, `FormatResult`, `parse_u64`, `parse_i64`, `parse_u64_hex`, `parse_u64_radix`, `format_u64`, `format_i64`, `format_u64_hex`, `format_u64_hex_padded`.
- **`operations/unicode.omg`**: `fold_unicode_scalar`, `utf8_equal_ignore_case_basic`, `next_grapheme_boundary`, `prev_grapheme_boundary`, `CanonicalDecomposition`, `CanonicalComposition`, `decompose_latin1_scalar`, `compose_latin1_pair`.

### `buffers/`
- **`buffers/writer.omg`**: `BufferCursor`, `cursor_new`, `cursor_written`, `write_byte`, `write_bytes`, `write_u64`, `write_i64`, `write_hex`, `write_hex_padded`.
- **`buffers/builder.omg`**: `Utf8Builder`, `builder_new`, `builder_clear`, `builder_written`, `builder_as_utf8`, `builder_is_valid_utf8`, `push_utf8`, `push_checked_utf8`, `push_scalar`, `push_u64`, `push_i64`, `push_hex`, `push_hex_padded`.

## Usage Example

```omega
use {strings}/buffers/builder.omg as utf8_builder;
use {strings}/encodings/domains.omg as domains;
use {strings}/encodings/shift_jis.omg as shift_jis;

machine format_banner(
    shift_jis_title: @[u8],
    output_buffer: @mutable [u8]
) -> u64
    reaches none
{
    mutable decoded: [u8; 64];
    let result: |domains|::TranscodeResult = |shift_jis|::shift_jis_to_utf8(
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
