# rattle-tar

Pure-Rattle **POSIX.1-1988 / UStar `.tar` archive builder & reader** with octal header checksum verification and strict **Zip-Slip path-traversal protection** for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **UStar 512-Byte Block Archive Codec (`TarBuilder`, `TarArchive`)** — Encodes and parses regular files, directories, and symbolic links with long-path UStar `prefix`/`name` splitting (up to 255 bytes) and 1024-byte zero EOF trailers.
- **Header Checksum Verification** — Validates 512-byte header checksums (supporting both standard unsigned and historical signed sums) before trusting entry lengths.
- **Zip-Slip & Traversal Defense (`sanitize_archive_path`)** — Rejects leading `/`, Windows drive prefixes, NUL bytes, and `..` parent traversal segments on both archive creation and extraction, including symlink target traversal checks.

## Bazel Usage

```python
bazel_dep(name = "rattle_tar", version = "0.1.0")
git_override(
    module_name = "rattle_tar",
    remote = "https://github.com/PraxisGrove/rattle-tar.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
