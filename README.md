# Ast_fas_apk

Ast_fas 的 Android APK 发布仓库（开源）。

## 最新版本

**v2.0.2**（2026-12-31）

- 检查更新下载完成后，安装包会保留到系统 Download 目录（`/storage/emulated/0/Download/`），再调起系统安装器；安装失败也能从 Download 手动安装。
- 下载优先走加速镜像：ghproxy.net → gh-proxy.com → GitHub 直连，失败自动切换，并校验下载内容为有效 APK。
- 基于 2.0.0-cleanup，包含设置 → 关于的「清理调度」。

[下载 Ast_fas-2.0.2.apk](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.2/Ast_fas-2.0.2.apk) · [Release 说明](https://github.com/Ast0502/Ast_fas_apk/releases/tag/v2.0.2)

## 历史版本

| 版本 | 更新内容 | 下载 |
| --- | --- | --- |
| v2.0.2 | 安装包保留到 Download；检查更新走加速镜像 | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.2/Ast_fas-2.0.2.apk) |
| v2.0.1 | 新增清理调度；检查更新下载优先走加速镜像（预发布调试版） | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.1/Ast_fas-2.0.1.apk) |
| v2.0.0-cleanup | 2.0.0 清理调试版（预发布，versionCode 25，debuggable） | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.0-cleanup/Ast_fas-2.0.0-cleanup.apk) |
| v2.0.0 | 新增从已安装应用选择；内置 FAS 核心 | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.0/Ast_fas-2.0.0.apk) |
| v1.0.21 | 设置 → 关于新增「检查更新」；应用内下载并调起系统安装器 | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v1.0.21/Ast_fas-1.0.21-debug.apk) |
| v1.0.20 | 恢复玻璃悬浮底栏；Miuix 主题与卡片调整 | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v1.0.20/Ast_fas-1.0.20-debug.apk) |

> 应用内「检查更新」读取最新稳定版。`v2.0.1` 和 `v2.0.0-cleanup` 为预发布调试版本，不进入稳定更新通道。
> `v2.0.1` 与 `v2.0.2` 使用同一调试签名，可直接覆盖升级；`v2.0.0` / `v2.0.0-cleanup` 签名不同，需先卸载旧版。

## 说明

- 本仓库用于分发 Ast_fas 的 APK 安装包及版本更新说明。
- 源码仓库为私有仓库，不对外公开。
