HachimiAOSP
=============

**English** | [简体中文](README_CN.md)

---

**HachimiAOSP** is an experimental project built on AOSP, cutting out bloat while delivering practical features and everyday refinements.

## Sync

Initialize a local workspace (use `--depth=1` to save disk space):

```bash
repo init --repo-url=https://github.com/bkToolbox/git-repo.git --repo-branch=main --no-repo-verify -u https://github.com/HachimiAOSP/android_manifest -b 17.2 --git-lfs --depth=1
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

## Build

> [!TIP]
> HachimiAOSP is compatible with standard LineageOS device trees, so you can build with a standard LineageOS device tree (conversion required).

### Converting a LineageOS Device Tree

Use the built-in **OhMyTool (`omt`)** after sourcing `build/envsetup.sh`:

```bash
. build/envsetup.sh
omt
omt check <device>
```

- Interactive migration: `omt migrate <device>` (supports device codename or path, e.g. `device/<vendor>/<device>`)
- Non-interactive migration: `omt migrate <device> --profile common_full_phone.mk --maintainer YourName -y`
- Normalize a non-Lineage product entry back to LineageOS format first if needed: `omt to-los <device>`
- Run `omt --help` or `omt migrate --help` for all supported profiles and flags.

### Building

HachimiAOSP builds with [`uni`](https://github.com/bkToolbox/uni) and [`n2`](https://github.com/bkToolbox/n2) by default.

```bash
. build/envsetup.sh
lunch hachimi_<device>-cp4a-userdebug
uni otapackage
```

### Common Options

- Limit parallel jobs: `uni -j$(nproc) otapackage` (by default `uni` auto-scales concurrency based on CPU and memory pressure)
- Publish renamed release packages: `uni release` (OTA, `hachimi-<version>_<date>-<codename>-package.zip`) or `uni release-fastboot` (fastboot, `hachimi-<version>_<date>-<codename>-fastboot.zip`)
- Sign a release build: `uni --gen-keys=<keys_dir>` then `uni --sign=<keys_dir> release`
- Build a single module: `uni SystemUI` (add `-i` to install the built APK via ADB)
- Fast incremental / recovery builds: `uni --reuse-graph <target>` (skip source check) or `uni --reuse-outputs otapackage` (reuse unlogged outputs while re-checking APIs)
- Preview schedule or disable TUI: `uni --dry-run otapackage`, `uni --tui=off otapackage`
- Switch Ninja executor if needed: `SOONG_NINJA=siso uni otapackage` or `SOONG_NINJA=n2 m otapackage`
- Run `uni --help` for the full list of options.
