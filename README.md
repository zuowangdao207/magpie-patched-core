# Magpie patched core

Magpie Android 外壳（`zuowangdao207/magpie-android`）使用的带补丁 arm64-v8a 内核发布仓库。

- 工作流每 15 分钟检查上游 `yetone/magpie` 最新版本
- 拉取源码并应用 `patches/magpie-plugin-upgrade.patch`
- 编译并以 `core-vX` Release 发布 `magpie-core-arm64-android` 资产
