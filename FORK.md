# About this fork

This repository is a fork of [realm/realm-core](https://github.com/realm/realm-core).
This file describes what the fork is for and the rules its branches, tags and
release follow. Everything not mentioned here is upstream's and is left as it is.

## Purpose

MongoDB has deprecated Realm and no longer develops it as a product. The
upstream repositories, and the CDN (`static.realm.io`) that their builds
download prebuilt binaries from, can change or disappear.

This fork exists for one consumer:
[thanakhi/realm-dart-ais](https://github.com/thanakhi/realm-dart-ais), which
builds Realm Core from source through a git submodule
(`packages/realm_dart/src/realm-core`). The fork keeps that build reproducible
without the upstream repository and without the upstream CDN.

It is not a general-purpose distribution of Realm Core:

- No versions of the library are released here. The only release,
  `deps-mirror`, holds build inputs (see [Dependency mirror](#dependency-mirror)).
- Fork commits are kept to the minimum the purpose above needs. So far that is
  where the build downloads its inputs from, and documentation. New features
  are not developed here.
- The issue tracker is disabled.

## Branches

The default branch is `master`. The fork's documentation lives on `community`.

| Branch | Content | Fork commits |
|---|---|---|
| `master` | A copy of upstream's `master`. It is not synchronized automatically and can be behind upstream. | None. |
| `community` | Upstream's `community` branch, plus the fork's documentation: this file, the notice at the top of `README.md`, and [`mirror/`](mirror/). | Documentation only. Source and build files stay identical to upstream. |
| `ais/<core version>`, for example [`ais/20.0.1`](https://github.com/thanakhi/realm-core-ais/tree/ais/20.0.1) | The upstream tag `v<core version>`, plus the fork's commits for that version. So far these only make the version download its prebuilt dependencies from the mirror. These are the branches the realm-dart-ais submodule is meant to pin. | Kept as small as possible. Build files only so far. |
| any other `ais/<name>` | A short-lived work branch. It is merged into one of the branches above through a pull request. | |

Rules for every branch:

- No force pushes and no rebasing of pushed commits. History is only added to.
- Newer upstream commits come in by fast-forward (`master`) or by merge
  (`community`).
- An `ais/<core version>` branch never moves to another upstream version. A new
  version gets a new branch.

## Tags

- Upstream tags are kept unchanged. Every tag this fork shares with upstream
  points at the same object as upstream's tag of the same name, and the fork
  does not move or delete tags. The fork does not carry every upstream tag; a
  missing one can be fetched from upstream and pushed as it is.
- The fork creates no version tags. Versions are upstream's `v*` tags.
- `deps-mirror` is the one tag the fork added. It is a lightweight tag that
  anchors the [`deps-mirror` release](https://github.com/thanakhi/realm-core-ais/releases/tag/deps-mirror)
  to the commit that first added `mirror/`. It is not a version of Realm Core,
  and `mirror/` at that tag is older than `mirror/` on `community`.

`git describe --tags` can return `deps-mirror-<n>-g<sha>` on a branch that
contains the tagged commit. The top-level `CMakeLists.txt` derives
`REALM_VERSION` that way when it is not set. On such a branch, pass
`-DREALM_VERSION=<version>` to CMake, or use `git describe --tags --match 'v*'`.
`ais/<core version>` branches start from an upstream tag and do not contain the
tagged commit.

## Dependency mirror

The `deps-mirror` release holds copies of the prebuilt archives that the Realm
builds download from `static.realm.io`. The archives are release assets; they
are not stored in git. An asset is downloaded from:

```
https://github.com/thanakhi/realm-core-ais/releases/download/deps-mirror/<asset name>
```

GitHub answers that URL with a redirect, so the client has to follow redirects.
The release is a flat list of assets, so some names differ from the file names
on the CDN.

The details are kept in one place, on `community`:

- [`mirror/README.md`](mirror/README.md): what is mirrored and for which build,
  how CDN paths map to asset names, how the files were checked, and how to
  verify a download.
- [`mirror/MANIFEST.tsv`](mirror/MANIFEST.tsv): one row per file, with its
  source URL, asset name, size, SHA-256, and whether it is in the release.

Which branches use the mirror:

- `ais/<core version>` branches download from the release and check each
  archive against a SHA-256 pinned in `tools/cmake/AcquireRealmDependency.cmake`.
- `master` and `community` carry upstream's build files unchanged, so a build
  of those branches still downloads from `static.realm.io`.

The Linux cross-compilation toolchains (`toolchains/v3/<triplet>.tar.zst`) are
not in the release.
[`tools/cmake/linux.toolchain.base.cmake`](tools/cmake/linux.toolchain.base.cmake)
is unchanged on every branch and still downloads them from `static.realm.io`.
This affects only builds that select one of the
`tools/cmake/*-linux-*.toolchain.cmake` files. The CMake presets of
realm-dart-ais do not use them.

## CI and workflows

Nothing builds or tests the commits pushed to this repository.

- GitHub Actions has no workflow registered for this fork:
  `GET /repos/thanakhi/realm-core-ais/actions/workflows` returns
  `total_count: 0`. The files under [`.github/workflows/`](.github/workflows/)
  are upstream's and do not run here.
- [`evergreen/`](evergreen/), [`Jenkinsfile`](Jenkinsfile) and
  [`nightly.Jenkinsfile`](nightly.Jenkinsfile) are upstream's CI definitions
  for MongoDB's own infrastructure. They are still in the tree, unchanged, and
  nothing runs them for this fork. They also still mention `static.realm.io`;
  they are not on a build path of this fork.

The proof that an `ais/<core version>` branch builds is the CI of
realm-dart-ais, which checks this repository out as a submodule and builds it
for its target platforms. A change here is verified only after realm-dart-ais
has pinned the new commit and its CI has passed.

## Preparing the next `ais/<core version>` branch

Do this when realm-dart-ais moves to a Realm Core version that has no `ais/`
branch yet.

1. **Mirror first.** List the archives that version can download: the
   dependency versions in `dependencies.yml` at the upstream tag
   (`OPENSSL_VERSION`, and `ZLIB_VERSION` on versions that have it), combined
   with the target map in `tools/cmake/AcquireRealmDependency.cmake`. Each
   archive must be in [`mirror/MANIFEST.tsv`](mirror/MANIFEST.tsv) with status
   `ok`. Add a missing archive to the `deps-mirror` release and to the manifest
   before changing the build.
2. **Branch from the upstream tag.** Create `ais/<core version>` at
   `v<core version>`, with no other commits. If the fork does not have that
   tag, fetch it from upstream and push it unchanged.
3. **Add the fork commit.** Make the same change `ais/20.0.1` carries
   ([diff](https://github.com/thanakhi/realm-core-ais/compare/v20.0.1...ais/20.0.1)):
   in `tools/cmake/AcquireRealmDependency.cmake`, download from the release
   URL, pin the SHA-256 from the manifest for every archive this version can
   request, pass it to `file(DOWNLOAD ... EXPECTED_HASH ...)`, and stop the
   configure step for an archive that has no pinned hash. The hash table
   belongs to one set of dependency versions, so build it from the manifest
   instead of copying it from another branch. Merge the commit into
   `ais/<core version>` through a pull request.
4. **Re-pin realm-dart-ais.** Point its submodule at the new head of
   `ais/<core version>` and let its CI run. The branch is proven when that CI
   passes and its log shows the archives coming from the release URL.
