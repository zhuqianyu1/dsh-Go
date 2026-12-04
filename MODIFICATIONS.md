# 修改说明（相对上游）

本仓库是 `ccch1mneyyy/dsh-Go` 的 fork，遵循上游 **AGPL-3.0** 许可证。
以下修改仅用于本机自签测试，未向上游提交，也不对外分发修改版安装包。

## 独立测试版（2026-12-04）

1. iOS Bundle Identifier 由 `io.github.ccch1mneyyy.dshgo` 改为 `io.github.ccch1mneyyy.dshgo.dev`，
   使测试版可与手机上已安装的正式版并存，互不覆盖。
2. App Group（`group.…dshgo`）与 widget 的 keychain access group（`…dshgo.companion-widget`）
   同步改为 `.dev` 变体，避免与正式版共享容器。
3. 新增 Info.plist 键 `DSHPhoneRemotePairingHost`：Swift 侧默认回退仍为 `10.7.0.1`，
   本构建将其设为 `127.0.0.1`，用于验证不依赖 LocalDevVPN 的本机回环连接。

未改动：Rust 侧 `self_route` 校验、业务逻辑、上游测试的期望值。

上游：https://github.com/ccch1mneyyy/dsh-Go
