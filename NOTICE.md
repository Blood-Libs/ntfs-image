# NOTICE

`ntfs_image` (`Blood-Libs/ntfs-image`) is an independent, clean-room pure Blood (`v0.0.26`)
implementation of a Microsoft NTFS filesystem image binary codec, LZNT1 decompressor,
zero-allocation read-only view, and canonical in-memory NTFS image writer.

## Upstream Reference Studied

- **Project:** `ColinFinck/ntfs` (crate `ntfs` `0.4.0`)
  - **Repository:** <https://github.com/ColinFinck/ntfs>
  - **Commit SHA studied:** `47ae0168f6c607208b27c61ed89b4ffac9a3c99a` (crate version `0.4.0`)
  - **Original Copyright:** Copyright 2021–2026 Colin Finck `<colin@reactos.org>`
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Microsoft NTFS Filesystem Format & MS-XCA LZNT1 Compression:**
  - Volume Boot Record (VBR) & BIOS Parameter Block (BPB): OEM ID `"NTFS    "`, signature
    `0x55 0xAA`, `bytes_per_sector` (`512..=4096`), `sectors_per_cluster` (classic & large
    negative binary exponents), `mft_lcn` / `mft_mirror_lcn`, signed-byte record sizes
    (`clusters_per_file_record` / `clusters_per_index_block`), and 64-bit volume serial number.
  - Master File Table (`"FILE"`) records, 48+16-bit `FileRecordRef`, and Update Sequence Array
    (USA) fixup verification & encoding across 512-byte sector tails.
  - NTFS Attribute headers (resident & non-resident), variable-length Data Runs (signed LCN
    deltas & sparse runs), `$STANDARD_INFORMATION`, `$ATTRIBUTE_LIST`, `$FILE_NAME` (UTF-16LE),
    `$VOLUME_NAME`, `$VOLUME_INFORMATION`, `$DATA`, `$INDEX_ROOT`, `$INDEX_ALLOCATION` (`"INDX"`),
    and `$BITMAP`.
  - Directory B-tree traversal (`$INDEX_ROOT` + multi-block `"INDX"` subnodes) and O(log N)
    case-insensitive path lookup.
  - MS-XCA / NTFS LZNT1 chunk decompression (4096-byte chunks, compressed & raw modes, dynamic
    displacement/length bit splitting) with anti-zip-bomb `NtfsLimits`.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see `LICENSE`).
