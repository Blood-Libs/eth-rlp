# Changelog

All notable changes to `eth_rlp` (`Blood-Libs/eth-rlp`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Canonical Primitives & Big Integers (`header.blood`):**
  - Complete Ethereum Yellow Paper Appendix B prefix constants and `@derive(Copy, Eq, Show)`
    `RlpError` matching `alloy-rlp 0.3.17` (`Overflow`, `LeadingZero`, `InputTooShort`,
    `NonCanonicalSingleByte`, `NonCanonicalSize`, `UnexpectedLength`, `UnexpectedString`,
    `UnexpectedList`, `ListLengthMismatch`, `Custom`, `MaxDepthExceeded`, `BufferTooSmall`).
  - `RlpHeader`, `decode_header` (all 5 canonical rules + overflow-safe bounds checks),
    `encode_header_into`, `header_length`, `length_of_length`, `payload_length_from_length`,
    `be_u64_len`, `@derive(Copy, Eq, Show)` `U128` and `U256`, and `encoded_len_*` helpers.
- **Zero-Alloc Streaming Reader & Validator (`reader.blood`):**
  - `@derive(Copy)` `RlpReader` (`read_bool`, `read_u8..u64`, `read_u128`, `read_u256`,
    `read_bytes_view`, `read_fixed_20` / `read_fixed_20_view`, `read_fixed_32` /
    `read_fixed_32_view`, SIMD UTF-8 `read_str_view`, owned `read_str`, `enter_list`,
    `enter_list_iter`, `next_raw_item`, `skip_item`, `peek_header`, `is_empty`, `finish`,
    `expect_end`), `RlpRawItem`, `RlpListIter`, iterative zero-alloc `validate_rlp` /
    `validate_rlp_prefix`, and owned `RlpValue` DOM decoder.
- **Zero-Alloc & Growable Writers (`writer.blood`):**
  - Zero-allocation `SliceRlpWriter` (`mut [u8]`) and growable `RlpWriter` (`std.bytes.Bytes`)
    supporting all primitives, `U128`, `U256`, fixed 20/32-byte arrays, byte slices, UTF-8
    strings, list headers, raw slices, and `RlpValue` trees, plus list payload-length helpers.
- **Verification Suite (`header_tests.blood`, `reader_writer_tests.blood`, `budget_property_tests.blood`):**
  - 51 BIR VM tests covering all official Yellow Paper Appendix B vectors, all non-canonical
    rejections and `alloy-rlp 0.3.17` error parity cases, Ethereum BlockHeader + EIP-1559
    AccessList round-trips, `@budget(max_heap_allocs: 0)` zero-allocation proofs, `std.Tape`
    property tests, and zero-trap fuzzing.
