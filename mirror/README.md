# deps-mirror

Copies of the prebuilt binaries that the Realm builds download from MongoDB's
CDN (`https://static.realm.io/`). MongoDB has stopped developing Realm, so that
CDN can go away at any time. This mirror keeps the files this fork depends on.

The binaries are **not** stored in git. They are published as assets of the
GitHub Release tagged `deps-mirror` on this repository, under the names in the
`asset_name` column of [`MANIFEST.tsv`](MANIFEST.tsv), next to a
`SHA256SUMS.txt`. Only rows whose `status` is `ok` are in the release; the
Linux toolchains are not (see below).

## What is mirrored

| Group | Files | Downloaded by |
|---|---|---|
| OpenSSL 3.3.1 | 14 | realm-core v20.x on Android / Linux / Windows (`OPENSSL_VERSION` in `dependencies.yml`, `tools/cmake/AcquireRealmDependency.cmake`) |
| OpenSSL 3.2.0 | 14 | realm-core v14.11.0, same mechanism |
| zlib 1.2.13 | 10 | realm-core v14.11.0 on Windows and on Linux with the Realm toolchain |
| Linux toolchains v3 (**not in the release**) | 3 | `tools/cmake/*-linux-*.toolchain.cmake` via `linux.toolchain.base.cmake` |
| realm-dart 20.2.0 and 3.5.0 | 10 | the realm-dart `install` command (one archive per OS) |
| realm-core v20.1.4 xcframework | 1 | realm-swift `scripts/download-core.sh` |

OpenSSL and zlib cover every target the `AcquireRealmDependency.cmake` target
map can request (Android, Linux, Windows, UWP), not only the ones in use today.
zlib has no Android archive on the CDN; Android builds link the system libz.

## Linux toolchains are not in the release

The three `toolchains/v3/<triplet>.tar.zst` archives were removed from the
release on 2026-12-23; this fork does not redistribute them. Their source is
still `https://static.realm.io/toolchains/v3/<triplet>.tar.zst`, and
`tools/cmake/linux.toolchain.base.cmake` is unchanged and keeps downloading
from there. They are not on the realm-dart build path. The manifest keeps their
size and sha256, so a copy obtained elsewhere can still be verified.

## Asset names

Release assets live in one flat namespace, so some files are renamed:

| Source path under `static.realm.io` | Asset name |
|---|---|
| `downloads/dependencies/<dep>/<ver>/<file>` | `<file>` (unchanged) |
| `downloads/dart/<ver>/<os>.tar.gz` | `dart-<ver>-<os>.tar.gz` |
| `toolchains/v3/<triplet>.tar.zst` | `toolchain-v3-<triplet>.tar.zst` (manifest only, not in the release) |
| `downloads/core/v20.1.4/cocoa/<file>` | `<file>` (unchanged) |

## MANIFEST.tsv

Tab-separated, one row per file:

| Column | Meaning |
|---|---|
| `source_url` | where the file was downloaded from |
| `asset_name` | name of the release asset |
| `bytes` | size on disk; equal to the source `Content-Length` |
| `sha256` | SHA-256 of the downloaded file |
| `source_last_modified` | `Last-Modified` header of the source |
| `downloaded_utc` | when the download finished |
| `status` | `ok` = in the release; `dead:<HTTP code>` = the source could not be fetched; `removed-from-release:<date>` = downloaded and verified, then taken out of the release on that date |
| `origin` | `ticket` = requested explicitly, `cmake-target-map` = added because the cmake target map can request it |

## How the files were checked

Each file was downloaded with `curl`, compared against the source
`Content-Length`, hashed, and tested with `gzip -t` / `zstd -t` / `xz -t`.
Nothing was extracted or executed. The MD5 of each toolchain archive matches
the `_TOOLCHAIN_MD5` pinned in its `tools/cmake/*.toolchain.cmake` file.

`SHA256SUMS.txt` in the release lists the archives that are in the release, one
line per asset. To check a downloaded set, run this in the folder that holds
the archives and `SHA256SUMS.txt`:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Add `--ignore-missing` when only some of the archives were downloaded.

## Which builds use the mirror

This file describes the mirrored files, not the builds. Which branches download
from the release and which still download from `static.realm.io` is described
in [`FORK.md`](../FORK.md#dependency-mirror) at the repository root.
