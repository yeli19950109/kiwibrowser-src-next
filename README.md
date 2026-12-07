# YGoBrowser

YGoBrowser 是 yeli19950109 独立维护的 Android 浏览器移植项目，源自 Kiwi Browser。开发分支为 `dev`，目标版本为 Chromium `159.0.8154.58`，Android 应用 ID 为 `io.github.yeli19950109.browser`。此分支仍在开发中。

[上游 Kiwi Browser](https://github.com/kiwibrowser/src.next) · [Chromium 源码修订](https://github.com/chromium/chromium/commit/dddaafb376caed960222ec039fe068737c3bb2db)

## 构建

在 GitHub Actions 的 `build_apk.yml` 中选择 `dev`。工作流在固定的 Chromium 源码上应用 `.build/chromium-159/` 下的补丁，使用同目录的 `args.gn` 编译 arm64 APK。仓库根目录中的 Kiwi 历史源码可用于对照移植。可通过仓库变量 `CHROMIUM_ANDROID_RUNNER` 指定已有的 Linux 构建机标签。

开发 APK 使用每次构建临时生成的证书。不同构建之间覆盖安装需要同一签名密钥。构建通过后可从该次 Actions 的 artifacts 下载。

## 版权

本项目保留 Geometry OU (Kiwi Browser) 的版权声明、BSD 三条款及免责声明。APK 在 assets 中附带上游许可证，分发目录也包含一份副本。Chromium 及其第三方组件保留各自的许可证。[Kiwi 许可证全文](LICENSE)
