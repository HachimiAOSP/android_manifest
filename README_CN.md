HachimiAOSP
=============

[English](README.md) | **简体中文**

---

**HachimiAOSP** 是一个基于 AOSP 构建的实验性项目，在减少繁杂功能同时提供实用功能与日常体验优化。

## 同步源码

初始化本地工作区（使用 `--depth=1` 来节省磁盘空间）：

```bash
repo init --repo-url=https://github.com/bkToolbox/git-repo.git --repo-branch=main --no-repo-verify -u https://github.com/HachimiAOSP/android_manifest -b 17.2 --git-lfs --depth=1
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

## 构建

> [!TIP]
> HachimiAOSP 兼容标准的 LineageOS 设备树，你可以使用标准 LineageOS 设备树进行构建（需进行转换）。

```bash
. build/envsetup.sh
lunch hachimi_<device>-cp4a-userdebug
m bacon -j$(nproc --all)
```
