# `ntfs_image` (`Blood-Libs/ntfs-image`)

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/ntfs-image@v0.1.0 --name ntfs_image` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Pure Blood (`v0.0.26`) zero-allocation **Microsoft NTFS** filesystem image binary codec,
pure-Blood **LZNT1** decompressor, zero-allocation read-only view over `[u8]`, and canonical
in-memory `NtfsImageWriter` producing spec-compliant NTFS 3.1 images readable by `ntfs 0.4.0`
and Windows/NTFS-3G.

- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies.
- **Portable:** runs identically on Native LLVM, the Blood BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-Allocation Read & Decompression Path:** `NtfsView.parse`, `BootSector.parse`,
  `read_mft_record_into` + USA fixups, `AttributeIter`, `DataRunIter`, `IndexEntryIter`,
  `DirBTreeIter`, `lookup_path`, `read_file_into`, `utf16le_to_utf8_into`, and
  `lznt1_decompress_into` are proven heap-free via `@budget(max_heap_allocs: 0)`.

## Quick Start

Add `ntfs_image` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "ntfs_image", caps: [] }
    ]
    caps: []
}
```

### Reading an NTFS image with zero heap allocations

```blood
namespace my_app

pub fn read_config(image: [u8], mut out: [u8]) -> u64 fails { ntfs_image.NtfsError } {
    // Validates Boot Sector ("NTFS    " + 0x55AA) and $MFT record 0 (FILE + USA fixups)
    let fs: ntfs_image.NtfsView = ntfs_image.NtfsView.parse(image)?

    // Resolve path across $INDEX_ROOT and $INDEX_ALLOCATION ("INDX") B-trees
    let fref: ntfs_image.FileRecordRef = fs.lookup_path_str("/etc/conf/app.ini", true)?

    // Read resident, non-resident multi-run, sparse, or LZNT1-compressed file into caller buffer
    fs.read_file_into(fref.record_number, mut out)?
}
```

### Iterating a directory B-tree without allocating

```blood
namespace my_app

pub fn count_entries(image: [u8], dir_record: u64) -> u64 fails { ntfs_image.NtfsError } {
    let fs: ntfs_image.NtfsView = ntfs_image.NtfsView.parse(image)?
    let rec_buf: [u8; 4096] = [0u8; 4096]
    let node_buf: [u8; 4096] = [0u8; 4096]
    let hdr: ntfs_image.MftRecordHeader = fs.read_mft_record_into(dir_record, mut rec_buf)?
    let idx: ntfs_image.DirIndexView = ntfs_image.find_dir_index(
        rec_buf[0u64..fs.boot.file_record_size.to_u64()],
        hdr,
    )?
    let it: ntfs_image.DirBTreeIter = ntfs_image.DirBTreeIter.new(fs, idx)
    let count: u64 = 0u64
    loop {
        let .Some(_) = it.next(mut node_buf)? else { break }
        count += 1u64
    }
    count
}
```

### Building a spec-compliant NTFS 3.1 image in memory

```blood
namespace my_app

pub fn make_demo_image() -> Vec<u8> fails { ntfs_image.NtfsError } {
    let cfg: ntfs_image.NtfsWriterConfig = ntfs_image.NtfsWriterConfig.default_ntfs()
    let w: ntfs_image.NtfsImageWriter = ntfs_image.NtfsImageWriter.new(cfg)?
    let _ = w.add_dir("/docs")?
    let _ = w.add_file("/docs/hello.txt", "hello from ntfs_image\n")?
    let _ = w.add_compressed_file(
        "/docs/log.txt",
        "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
        ntfs_image.FILE_ATTR_ARCHIVE,
        ntfs_image.DEFAULT_NTFS_FILETIME,
    )?
    w.build()?
}
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `NtfsError`, `NtfsLimits`, checked arithmetic, LE helpers, zero-alloc UTF-16LE <-> UTF-8 codecs |
| `boot.blood` | VBR / BPB Boot Sector parser (`"NTFS    "`, `0x55 0xAA`, `512..=4096` sectors, signed-byte record sizes) |
| `mft.blood` | MFT `"FILE"` headers, 48+16-bit `FileRecordRef`, zero-alloc USA fixup verification & encoding, `MftRecordBuf` |
| `dataruns.blood` | Zero-alloc `@derive(Copy)` `DataRunIter` (positive/negative LCN deltas & sparse runs), offset resolver, and runlist encoder |
| `attr.blood` | Zero-alloc `AttributeIter` & `AttributeView` (resident & non-resident), `$STANDARD_INFORMATION`, `$FILE_NAME`, `$VOLUME_NAME`, `$VOLUME_INFORMATION`, `$ATTRIBUTE_LIST` |
| `lznt1.blood` | Pure-Blood MS-XCA / NTFS LZNT1 decompressor (`lznt1_decompress_into` zero-alloc + `lznt1_decompress`) with `NtfsLimits` + `lznt1_compress` |
| `index.blood` | `$INDEX_ROOT` + `$INDEX_ALLOCATION` (`"INDX"` + USA fixups), `IndexEntryIter`, zero-alloc in-order `DirBTreeIter`, `lookup_path`, and `NtfsView` |
| `writer.blood` | Canonical `NtfsImageWriter` (VBR/BPB, `$MFT`, `$MFTMirr`, `$Volume`, optional `$UpCase`, small & multi-block B-tree dirs, resident/multi-run/sparse/LZNT1 files, USA fixups) |
| `ntfs_tests.blood` | 22 unit & integration tests covering BPB, USA fixups, Data Runs, attributes, LZNT1, multi-block INDX B-trees, Unicode, `$UpCase`, and corruption handling |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip properties, and zero-trap fuzzing |

## Feature Parity vs Upstream (`ColinFinck/ntfs` v0.4.0)

| Feature | `ntfs` 0.4.0 (Rust) | `ntfs_image` 0.1.0 (Blood) | Notes |
|---|---|---|---|
| VBR / BPB validation (`512..=4096`B sectors, signed record sizes, large clusters) | Yes | Yes | Plus explicit `"NTFS    "` OEM ID check |
| MFT `"FILE"` headers & USA fixups | Yes (allocates `Vec<u8>`) | Yes (0 heap allocs) | Stack buffer `[u8; 4096]` in-place fixups |
| `FileRecordRef` (48-bit record + 16-bit seq) | Yes | Yes | Full encode/decode |
| `AttributeIter` (all types `0x10..0x100` + `0xFFFFFFFF`) | Yes | Yes | Zero-copy resident & non-resident slices |
| `DataRunIter` (positive/negative LCN deltas & sparse runs) | Yes | Yes | Proven 0 heap allocs |
| `$STANDARD_INFORMATION` (NTFS 1.x 48B & 3.x 72B + FILETIME) | Yes | Yes | Plus `filetime_to_unix_secs` / inverse |
| `$FILE_NAME` (4 namespaces, UTF-16LE -> UTF-8) | Yes | Yes | Full surrogate pair zero-alloc decoder |
| `$VOLUME_NAME` & `$VOLUME_INFORMATION` | Yes | Yes | Zero-alloc read from MFT record 3 |
| `$INDEX_ROOT` + `$INDEX_ALLOCATION` (`"INDX"` + USA fixups) | Yes | Yes | Exact in-order `DirBTreeIter` & O(log N) lookup |
| `lookup_path` (case-insensitive & case-sensitive) | Via `NtfsFileNameIndex::find` | Built-in | Both case-insensitive B-tree & exact scan |
| Resident, non-resident multi-run & sparse file reads | Yes | Yes | Zero-alloc `read_file_into` / `read_attr_range_into` |
| Pure-Blood LZNT1 NTFS decompression | No (uncompressed only) | Yes | Full MS-XCA LZNT1 + anti-zip-bomb `NtfsLimits` |
| Canonical NTFS Image Writer (`NtfsImageWriter`) | No (read-only) | Yes | Generates `ntfs 0.4.0`-compatible images |
| `$ATTRIBUTE_LIST` multi-record stitching (`0x20`) | Yes | Entry iterator | `AttributeListIter` parses entries; multi-record stream stitching planned for Phase 2 |
| `$UpCase` custom volume case-folding table (`record 10`) | Yes | Built-in ASCII/Latin-1 + writer `$UpCase` | Full arbitrary BMP `$UpCase` table loading in reader planned for Phase 2 |
| `$SECURITY_DESCRIPTOR` / `$OBJECT_ID` / `$REPARSE_POINT` typed parsers | Partial (`ObjectId`) | Raw attribute slice | Exposed via `AttributeView`; structured codecs planned for Phase 2 |

## Known Limitations (Phase 2)

- Multi-MFT-record attribute stitching via `$ATTRIBUTE_LIST` (`0x20`) is parsed at the entry level
  (`AttributeListIter`), while `NtfsView` currently reads attributes from the base MFT record.
- Case-insensitive comparisons use built-in ASCII + Latin-1 Supplement uppercase folding rather
  than loading an arbitrary custom `$UpCase` BMP table at runtime.
- EFS-encrypted (`ATTR_FLAG_ENCRYPTED`) streams are rejected cleanly with `UnsupportedStreamFlags`.

## Credits & License

Independent pure Blood implementation inspired by `ColinFinck/ntfs` (`MIT OR Apache-2.0`,
Copyright 2021–2026 Colin Finck) and the Microsoft NTFS Filesystem Format / MS-XCA specifications.
See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) (Apache-2.0).
