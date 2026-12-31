# `eth_rlp` — Pure Blood Zero-Alloc Ethereum RLP (Yellow Paper Appendix B) Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/eth-rlp@v0.1.0 --name eth_rlp` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room, zero-allocation **Ethereum Recursive Length Prefix (RLP)** binary wire codec
implementing the complete **Ethereum Yellow Paper Appendix B** specification in pure
**Blood `v0.0.26`**, interoperable byte-for-byte with `alloy-rlp 0.3.17`, `go-ethereum`,
and Ethereum EL/CL nodes.

Core capabilities:

- **Strict Canonical Primitives & Big Integers (`header.blood`, `@derive(Copy)` zero-alloc):**
  - Full `RlpError` taxonomy (`Overflow`, `LeadingZero`, `InputTooShort`,
    `NonCanonicalSingleByte`, `NonCanonicalSize`, `UnexpectedLength`, `UnexpectedString`,
    `UnexpectedList`, `ListLengthMismatch`, `Custom`, `MaxDepthExceeded`, `BufferTooSmall`).
  - `RlpHeader` + `decode_header` strictly enforcing all 5 canonical rules (single byte
    `[0x00..=0x7F]`, short string `[0x80..=0xB7]` rejecting `0x81 <0x80`, long string
    `[0xB8..=0xBF]` and long list `[0xF8..=0xFF]` rejecting leading zeros and lengths `< 56`,
    short list `[0xC0..=0xF7]`) with overflow-safe bounds checks.
  - `header_length`, `length_of_length`, `payload_length_from_length`, `encode_header_into`,
    and exact `encoded_len_*` sizing helpers for zero-alloc two-pass list encoding.
  - Canonical `@derive(Copy, Eq, Show)` `U128 { lo, hi }` and `U256 { w0, w1, w2, w3 }`
    minimal big-endian integer types (`0` -> `0x80`, zero leading zeros).
- **Zero-Alloc Streaming Reader & Iterative Validator (`reader.blood`, `@derive(Copy)`):**
  - `RlpReader` over `[u8]`: `read_bool`, `read_u8`, `read_u16`, `read_u32`, `read_u64`,
    `read_u128`, `read_u256`, `read_bytes_view` (zero-copy), `read_fixed_20` /
    `read_fixed_20_view` (Ethereum `Address`), `read_fixed_32` / `read_fixed_32_view`
    (`B256` / Hash), `read_str_view` (zero-copy SIMD UTF-8 validation via
    `std.bytes.validate_utf8`), `read_str` (owned `str`), `enter_list` (strictly delimited
    child `RlpReader`), `next_raw_item`, `skip_item`, `peek_header`, `is_empty`, `finish`,
    and `expect_end`.
  - Zero-alloc `RlpListIter` (`new`, `from_encoded_list`, `next`, `next_reader`) and
    iterative zero-alloc `validate_rlp` / `validate_rlp_prefix` (zero call-stack recursion,
    bounded depth up to `256` levels on the stack).
  - Generic owned `RlpValue` (`Bytes(Vec<u8>)` / `List(Vec<RlpValue>)`) DOM decoder and
    structural equality.
- **Zero-Alloc & Growable Writers (`writer.blood`):**
  - Zero-alloc `SliceRlpWriter` writing directly into caller-owned `mut [u8]` buffers and
    growable `RlpWriter` backed by `std.bytes.Bytes`, supporting all primitives, `U128`,
    `U256`, `Address` (`[u8; 20]`), `B256` (`[u8; 32]`), byte slices, UTF-8 strings,
    list headers, pre-encoded raw slices, and `RlpValue` trees.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only) — compiles identically to native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero allocations:** Verified with `@budget(max_heap_allocs: 0)` across
  `decode_header`, `encode_header_into`, `RlpReader`, `RlpListIter`, deep 64-level
  `validate_rlp`, `SliceRlpWriter`, and complete stack-only Ethereum BlockHeader +
  EIP-1559 Transaction + AccessList round-trips.
- **Zero lint findings:** Passes `blood check`, `blood test --engine vm` (`51` tests
  covering all Yellow Paper vectors, `alloy-rlp 0.3.17` error parity, `@budget(max_heap_allocs: 0)`
  proofs, `std.Tape` property tests, and zero-trap fuzzing), and `blood lint` (`0 lint findings`).

## Installation

Add `eth_rlp` to your `package.blood`:

```blood
Package {
    name: "my_eth_node"
    src: "."
    deps: [
        Dep { name: "eth_rlp", git: "https://github.com/Blood-Libs/eth-rlp", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Streaming Decode (`0` Heap Allocations)

```blood
eth_rlp.validate_rlp(wire, eth_rlp.DEFAULT_MAX_DEPTH)?

let r: eth_rlp.RlpReader = eth_rlp.RlpReader.new(wire)
let tx: eth_rlp.RlpReader = r.enter_list()?
let chain_id: u64 = tx.read_u64()?
let nonce: u64 = tx.read_u64()?
let max_priority_fee: eth_rlp.U128 = tx.read_u128()?
let max_fee: eth_rlp.U128 = tx.read_u128()?
let gas_limit: u64 = tx.read_u64()?
let to: [u8; 20] = tx.read_fixed_20()?
let value: eth_rlp.U128 = tx.read_u128()?
let calldata: [u8] = tx.read_bytes_view()?
let al: eth_rlp.RlpListIter = tx.enter_list_iter()?
loop {
    let .Some(item) = al.next()? else { break }
    let _ = item.raw.len()
}
tx.finish()?
r.expect_end()?
```

### Zero-Alloc Encoding with `SliceRlpWriter`

```blood
let buf: [u8; 256] = [0u8; 256]
let w: eth_rlp.SliceRlpWriter = eth_rlp.SliceRlpWriter.new()
let plen: u64 = eth_rlp.encoded_len_str("cat") + eth_rlp.encoded_len_str("dog")
w.write_list_header(mut buf, plen)?
w.write_str(mut buf, "cat")?
w.write_str(mut buf, "dog")?
let encoded: [u8] = buf[0u64..w.written_len()]
// encoded == [0xC8, 0x83, 'c', 'a', 't', 0x83, 'd', 'o', 'g']
```

## Parity & Coverage vs Upstream (`alloy-rlp 0.3.17` / Yellow Paper Appendix B)

| Feature / Area | `eth_rlp` `v0.1.0` | Upstream `alloy-rlp 0.3.17` | Notes |
|---|---|---|---|
| Canonical 5-Rule Header Codec | Complete (`RlpHeader`, `decode_header`, `encode_header_into`) | Complete (`Header::decode`, `Header::encode`) | Identical error semantics & cursor advancement on malformed inputs |
| Unsigned Integers (`bool`, `u8..u64`, `U128`, `U256`) | Complete (fast word-load + shift paths, built-in `U128`/`U256`) | `bool`, `u8..u128`, `NonZero*` (`U256` via external `ruint`) | Minimal big-endian canonicality (`0` -> `0x80`, rejects `0x00` & leading zeros) |
| Fixed Arrays (`[u8; 20]`, `[u8; 32]`) & Bytes/UTF-8 | Complete (`read_fixed_20`, `read_fixed_32`, `read_bytes_view`, SIMD `read_str_view`) | Complete (`[u8; N]`, `Bytes`, `BytesMut`, `Header::decode_str`) | Zero-copy views and fast `0x94`/`0xA0` paths |
| List Streaming & Raw Item Iteration | Complete (`enter_list`, `RlpListIter`, `next_raw_item`, `skip_item`) | Complete (`Rlp`, `Header::decode_raw`, `decode_append`) | `eth_rlp` avoids `Vec` allocation when iterating lists (`0` alloc) |
| Iterative Deep Validation | Complete (`validate_rlp`, `validate_rlp_prefix`, 0 alloc, depth-bounded) | Via `Header::decode_raw` (allocates `Vec` per list) | Non-recursive stack frame array up to 256 levels |
| Writers (Zero-Alloc Slice & Growable) | Complete (`SliceRlpWriter` `0` alloc + `RlpWriter`) | `Encodable::encode(&mut dyn BufMut)`, `encode_fixed_size` (`arrayvec`) | Exact `encoded_len_*` two-pass list sizing |
| Generic Tree DOM (`RlpValue`) | Complete (`RlpValue.Bytes` / `RlpValue.List`, decode/encode/Eq) | Out of core crate | Convenient for dynamic/untyped RLP inspection |
| Proc-Macro Derive (`RlpEncodable`/`RlpDecodable`) | Explicit zero-alloc reader/writer composition | `alloy-rlp-derive` proc-macros | Blood uses explicit `RlpReader` + `SliceRlpWriter` without hidden allocations |
| Memory Safety & Purity | `caps: []`, `0 unsafe`, `0` external deps | `#![no_std]` + `alloc` (`bytes`), uses `unsafe` slice loads | Both compile to freestanding `wasm32-unknown-unknown` with `0` host imports |

## Known Limitations

- `eth_rlp` `v0.1.0` intentionally uses explicit `RlpReader` / `SliceRlpWriter` composition
  rather than procedural derive macros; two-pass list length calculation is performed with
  the `encoded_len_*` helper functions.
- `validate_rlp` enforces a hard zero-allocation stack cap of `VALIDATE_STACK_CAP` (`256`)
  nesting levels; arbitrarily deeper pathological nesting returns `MaxDepthExceeded`.
- Typed Ethereum EIP-2718 transaction envelopes (leading type byte `0x01`/`0x02`/`0x03`
  before the RLP payload) are protocol-layer framing above raw RLP and are easily composed
  by inspecting/writing the 1-byte type tag before calling `RlpReader` / `SliceRlpWriter`.

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Upstream attribution (`alloy-rs/rlp` `0.3.17`) and Ethereum Yellow Paper Appendix B
references are documented in [`NOTICE.md`](NOTICE.md).
