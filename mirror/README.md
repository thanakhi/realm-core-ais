# deps-mirror

Copies of the prebuilt binaries that the Realm builds download from MongoDB's
CDN (`https://static.realm.io/`). MongoDB has stopped developing Realm, so that
CDN can go away at any time. This mirror keeps the files this fork depends on.

The binaries are **not** stored in git. They are published as assets of the
GitHub Release tagged `deps-mirror` on this repository, under the names in the
`asset_name` column of [`MANIFEST.tsv`](MANIFEST.tsv), next to a
`SHA256SUMS.txt`. The release is created only after the manifest has been
reviewed, so the manifest can exist before the release does.

## What is mirrored

| Group | Files | Downloaded by |
|---|---|---|
| OpenSSL 3.3.1 | 14 | realm-core v20.x on Android / Linux / Windows (`OPENSSL_VERSION` in `dependencies.yml`, `tools/cmake/AcquireRealmDependency.cmake`) |
| OpenSSL 3.2.0 | 14 | realm-core v14.11.0, same mechanism |
| zlib 1.2.13 | 10 | realm-core v14.11.0 on Windows and on Linux with the Realm toolchain |
| Linux toolchains v3 | 3 | `tools/cmake/*-linux-*.toolchain.cmake` via `linux.toolchain.base.cmake` |
| realm-dart 20.2.0 and 3.5.0 | 10 | the realm-dart `install` command (one archive per OS) |
| realm-core v20.1.4 xcframework | 1 | realm-swift `scripts/download-core.sh` |

OpenSSL and zlib cover every target the `AcquireRealmDependency.cmake` target
map can request (Android, Linux, Windows, UWP), not only the ones in use today.
zlib has no Android archive on the CDN; Android builds link the system libz.

## Asset names

Release assets live in one flat namespace, so some files are renamed:

| Source path under `static.realm.io` | Asset name |
|---|---|
| `downloads/dependencies/<dep>/<ver>/<file>` | `<file>` (unchanged) |
| `downloads/dart/<ver>/<os>.tar.gz` | `dart-<ver>-<os>.tar.gz` |
| `toolchains/v3/<triplet>.tar.zst` | `toolchain-v3-<triplet>.tar.zst` |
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
| `status` | `ok`, or `dead:<HTTP code>` if the source could not be fetched |
| `origin` | `ticket` = requested explicitly, `cmake-target-map` = added because the cmake target map can request it |

## How the files were checked

Each file was downloaded with `curl`, compared against the source
`Content-Length`, hashed, and tested with `gzip -t` / `zstd -t` / `xz -t`.
Nothing was extracted or executed. The MD5 of each toolchain archive matches
the `_TOOLCHAIN_MD5` pinned in its `tools/cmake/*.toolchain.cmake` file.

To check a downloaded set:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Not covered here

The builds still point at `static.realm.io`. Switching them to this mirror is a
separate change.
