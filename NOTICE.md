# Notices / 声明

## 本仓库代码

本仓库的构建脚本与 JNI shim 按 AGPL-3.0-only 授权，见 `LICENSE`，与父项目 AstroBox/BandBridge 一致。

## FFmpeg

本仓库不包含 FFmpeg 源码。构建脚本从 https://ffmpeg.org/releases/ 下载 **FFmpeg 3.4.13** 源码交叉编译。FFmpeg 按 LGPL-2.1-or-later 授权（本构建未启用 `--enable-gpl` 及 GPL 组件，仅启用 README/脚本所列解码器）。

源码要约：FFmpeg 3.4.13 对应源码可从 https://ffmpeg.org/releases/ffmpeg-3.4.13.tar.xz 取得；本仓库 `scripts/build-ffmpeg.sh` 记录了完整构建配置。分发构建产物 `.so` 时，须一并提供 FFmpeg 的 LGPL 许可证文本、版权声明与上述源码获取方式。
