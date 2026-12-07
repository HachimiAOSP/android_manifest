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

```bash
. build/envsetup.sh
lunch hachimi_<device>-cp4a-userdebug
m bacon -j$(nproc --all)
```
