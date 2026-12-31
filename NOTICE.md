# NOTICE

`eth_rlp` (`Blood-Libs/eth-rlp`) is an independent, clean-room pure Blood
implementation of the **Ethereum Recursive Length Prefix (RLP)** binary
serialization protocol (Ethereum Yellow Paper Appendix B), providing
zero-allocation `@derive(Copy)` streaming decoders, list iterators, iterative
validators, canonical `U128`/`U256` big-integer codecs, zero-allocation
(`SliceRlpWriter`) and growable (`RlpWriter`) encoders, and an owned `RlpValue`
DOM tree.

## Upstream Reference Studied

- **Project:** `alloy-rs/rlp` (crate `alloy-rlp` `0.3.17`, plus `alloy-rlp-derive` `0.3.17`)
  - **Repository:** <https://github.com/alloy-rs/rlp>
  - **Crates.io `alloy-rlp 0.3.17` VCS SHA (`.cargo_vcs_info.json`):** `09b1e5b59e04ef9b4a33be6a081a98c9f6078c42` (`path_in_vcs: crates/rlp`)
  - **Upstream Git `HEAD` inspected:** `24a4b38b4146dea7f8c7f762593de77e8809e680`
  - **Original Authors / Copyright:** Alloy Contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Ethereum Yellow Paper — Appendix B (Recursive Length Prefix):**
  - Rule 1 (`[0x00..=0x7F]`): single-byte byte string self-encoding (`header_len = 0`, `payload_length = 1`).
  - Rule 2 (`[0x80..=0xB7]`): short byte string (`0..=55` bytes), rejecting single byte `< 0x80` encoded with `0x81` (`NonCanonicalSingleByte`).
  - Rule 3 (`[0xB8..=0xBF]`): long byte string (`len_of_len = b - 0xB7`), rejecting leading-zero length prefixes (`LeadingZero`) and lengths `< 56` (`NonCanonicalSize`).
  - Rule 4 (`[0xC0..=0xF7]`): short list (`0..=55` payload bytes).
  - Rule 5 (`[0xF8..=0xFF]`): long list (`len_of_len = b - 0xF7`), rejecting leading-zero length prefixes (`LeadingZero`) and lengths `< 56` (`NonCanonicalSize`).
  - Minimal big-endian unsigned integer encoding (`0` -> `0x80`, `1..=127` -> `[v]`, no leading zero bytes) for `bool`, `u8`, `u16`, `u32`, `u64`, `U128`, and `U256`.
  - Fixed-length byte strings (Ethereum 20-byte `Address` via `0x94`, 32-byte `B256`/hash via `0xA0`) and UTF-8 string decoding.

## Upstream Compatibility Notes (`alloy-rlp 0.3.17`)

- `alloy-rlp 0.3.17` compiles in `#![no_std]` with `alloc` (`default-features = false, features = ["derive"]`) using `bytes` (`default-features = false`) and `alloy-rlp-derive` (proc-macro), with `unsafe` unchecked slice loads in `Header::decode` and `static_left_pad`.
- `eth_rlp` achieves full wire and error-taxonomy parity in pure Blood (`caps: []`, `0 unsafe`, `0` external dependencies), proven to perform **0 heap allocations** under `@budget(max_heap_allocs: 0)` for `decode_header`, `encode_header_into`, `RlpReader`, `RlpListIter`, iterative `validate_rlp` (including 64-level deep nesting), `SliceRlpWriter`, and complete stack-only Ethereum BlockHeader + EIP-1559 Transaction + AccessList round-trips.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
