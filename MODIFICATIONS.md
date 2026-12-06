# 修改说明（相对上游）

本仓库是 `ccch1mneyyy/dsh-Go` 的 fork，遵循上游 **AGPL-3.0** 许可证。
以下修改仅用于本机自签测试，未向上游提交，也不对外分发修改版安装包。

分支 `keep-tunnel` 基于上游 tag `v1.7.0`（commit 68de249）。

## 1. 独立测试版 Bundle ID

- 主 App `io.github.ccch1mneyyy.dshgo` → `io.github.ccch1mneyyy.dshgo.dev`
- `…dev.ShareExtension`、`…dev.CompanionWidget`、`…dev.PhoneRunner`、`…dev.RunnerTests`
- App Group `group.…dshgo.dev`，widget keychain access group `…dshgo.dev.companion-widget`
- UTI `…dshgo.dev.share`；URL Scheme 保持 `dshgo` 不变

## 2. 配对记录兼容 pymobiledevice3 的 527 结构

- Rust `PairingWire`：`identifier` 变为可选（有值仍按原规则校验）、`alt_irk` 接受 `peer_alt_irk`
  别名、显式声明 `remote_unlock_host_key`，仍保留 `deny_unknown_fields`
- Swift `IOSPhonePairingRecord.normalized`：`identifier` 缺失时用公钥前 16 字节的十六进制派生
- 两个新开关：`DSHPhoneRemotePairingHost`（本构建 `10.7.0.1`）、`DSHPhoneKeepTunnelAcrossTasks`

## 3. 隧道跨任务复用（自用构建）

- `IOSPhoneCoreDevice.prepare`：配对代际不变、仅 owner 变化且无在途请求时，接管同一条隧道
  并续期，而不是拆除重建
- `IOSPhoneRunner.retireConnection`：只有「换任务」这条路径可能保留隧道；授权失效、引擎退出、
  取消准备、切回 XCTest 仍然释放原生句柄
- 默认关闭；本构建通过 `DSHPhoneKeepTunnelAcrossTasks = true` 打开

## 4. 构建产物

- `dsh-go-1.7.0-dev.ipa`：未签名设备包
- `phone-runner-unsigned.zip`：未签名的 `PhoneRunnerUITests-Runner.app`，用于本机签名后安装

未改动：业务逻辑、上游测试的既有断言、`stopCoreForXCTest` 的拆除前提。

上游：https://github.com/ccch1mneyyy/dsh-Go
