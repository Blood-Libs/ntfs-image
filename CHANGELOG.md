# Changelog

All notable changes to `ntfs_image` (`Blood-Libs/ntfs-image`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Limits & UTF-16LE Codecs (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `NtfsError` and `NtfsLimits` (anti-zip-bomb
    `max_decompressed_bytes`, `max_btree_depth`, `max_dir_entries`, `max_path_depth`).
  - Overflow-checked `u64` arithmetic, little-endian load/store helpers, and zero-alloc
    UTF-16LE <-> UTF-8 conversion with full UTF-16 surrogate-pair decoding and NTFS case-folding.
- **VBR / BPB Boot Sector (`boot.blood`):**
  - Strict validation of OEM ID `"NTFS    "`, `0x55 0xAA` signature, `512..=4096` power-of-two
    sector sizes, classic and Windows large-cluster negative-exponent `sectors_per_cluster`,
    signed-byte `clusters_per_file_record` & `clusters_per_index_block`, `mft_lcn`, and
    64-bit `volume_serial_number`.
- **MFT `"FILE"` Records & USA Fixup Array (`mft.blood`):**
  - 42B/48B `MftRecordHeader`, 48+16-bit `FileRecordRef`, zero-alloc in-place `apply_usa_fixups`
    and `encode_usa_fixups` over 512-byte sector tails, and stack-allocated `MftRecordBuf`.
- **Attributes, Data Runs & Typed Decoders (`dataruns.blood`, `attr.blood`):**
  - Zero-alloc `DataRunIter` (positive/negative signed LCN deltas and sparse runs) and encoder.
  - Zero-alloc `AttributeIter` & `AttributeView` covering all NTFS attribute types (`0x10..0x100`
    + `0xFFFFFFFF`), resident & non-resident headers, `$STANDARD_INFORMATION` (48B & 72B +
    FILETIME helpers), `$FILE_NAME` (all 4 namespaces), `$VOLUME_NAME`, `$VOLUME_INFORMATION`,
    and `$ATTRIBUTE_LIST`.
- **Pure-Blood LZNT1 Decompressor (`lznt1.blood`):**
  - Complete MS-XCA / NTFS LZNT1 chunk decoder (4096B chunks, compressed & raw modes, dynamic
    `offset_bits`/`length_bits` split, overlapping RLE copy) in both zero-alloc
    `lznt1_decompress_into` and allocating `lznt1_decompress`, plus `lznt1_compress`.
- **Directory B-Trees & Zero-Alloc `NtfsView` (`index.blood`):**
  - `$INDEX_ROOT`, `$INDEX_ALLOCATION` (`"INDX"` + USA fixup + VCN check), `IndexEntryIter`,
    zero-alloc in-order `DirBTreeIter` matching upstream `ntfs::NtfsIndexEntries`, `lookup_path`
    (case-insensitive B-tree descent & case-sensitive scan), and `read_file_into` supporting
    resident, non-resident multi-run, sparse, and LZNT1-compressed streams.
- **Canonical NTFS Image Writer (`writer.blood`):**
  - `NtfsImageWriter` generating spec-compliant NTFS 3.1 images (`$MFT`, `$MFTMirr`, `$Volume`,
    optional `$UpCase`, small & multi-block depth-1/depth-2 `"INDX"` B-tree directories, resident,
    multi-run negative-delta, sparse, and LZNT1-compressed files with valid USA fixups).
- **Verification Suite (`ntfs_tests.blood`, `property_tests.blood`):**
  - 28 tests in BIR VM including `@budget(max_heap_allocs: 0)` proofs across the entire read &
    LZNT1 stack, `std.Tape` round-trip properties, and zero-trap fuzzing.
