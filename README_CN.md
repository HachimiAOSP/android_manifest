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

### 转换 LineageOS 设备树

加载 `build/envsetup.sh` 后，使用内置的 **OhMyTool（`omt`）** 完成设备树迁移与校验：

```bash
. build/envsetup.sh
omt
omt check <device>
```

- 交互式迁移：`omt migrate <device>`（支持传设备代号或目录路径，如 `device/<vendor>/<device>`）
- 非交互式迁移：`omt migrate <device> --profile common_full_phone.mk --maintainer 你的名字 -y`
- 如需先将非标准 Lineage 产品配置规范化：`omt to-los <device>`
- 执行 `omt --help` 或 `omt migrate --help` 查看完整预设与参数说明。

### 开始构建

HachimiAOSP 默认使用 [`uni`](https://github.com/bkToolbox/uni) 与 [`n2`](https://github.com/bkToolbox/n2) 进行构建。

```bash
. build/envsetup.sh
lunch hachimi_<device>-cp4a-userdebug
uni otapackage
```

### 常用选项

- 指定并行上限：`uni -j$(nproc) otapackage`（不传 `-j` 时 `uni` 会按 CPU 与内存压力自动调节并行度）
- 输出带命名的发布包：`uni release`（OTA 包：`hachimi-<version>_<date>-<codename>-package.zip`）或 `uni release-fastboot`（fastboot 包：`hachimi-<version>_<date>-<codename>-fastboot.zip`）
- 签名构建：先执行 `uni --gen-keys=<密钥目录>`，再执行 `uni --sign=<密钥目录> release`
- 单模块构建：`uni SystemUI`（加 `-i` 可在构建完成后通过 ADB 直接安装 APK）
- 增量与断点恢复：`uni --reuse-graph <target>`（跳过源码检查复用构建图）或 `uni --reuse-outputs otapackage`（复用未记录产物并重检 API）
- 预览调度与界面控制：`uni --dry-run otapackage`、`uni --tui=off otapackage`
- 手动切换执行器：`SOONG_NINJA=siso uni otapackage`，直接调用 `m` 时可用 `SOONG_NINJA=n2 m otapackage`
- 执行 `uni --help` 查看完整参数说明。
