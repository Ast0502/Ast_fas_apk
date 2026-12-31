# Ast_fas_apk

Ast_fas 的 Android APK 发布仓库（开源）。

## 最新版本

**v2.0.0**（2026-12-30）

- 新增「从已安装应用选择」：异步读取可启动应用，支持搜索，首批显示 6 个，滑到底部每次追加 10 个。
- 内置 FAS 核心；旧版独立模块需先停用并重启。
- 保留 COUI / Miuix 双外观，以及设置 → 关于的「检查更新」、应用内下载和系统安装器调起。

[下载 Ast_fas-2.0.0.apk](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.0/Ast_fas-2.0.0.apk) · [Release 说明](https://github.com/Ast0502/Ast_fas_apk/releases/tag/v2.0.0)

## 历史版本

| 版本 | 更新内容 | 下载 |
| --- | --- | --- |
| v2.0.1 | 新增清理调度；检查更新下载优先走加速镜像（预发布调试版） | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.1/Ast_fas-2.0.1.apk) |
| v2.0.0-cleanup | 2.0.0 清理调试版（预发布，versionCode 25，debuggable） | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.0-cleanup/Ast_fas-2.0.0-cleanup.apk) |
| v2.0.0 | 新增从已安装应用选择；内置 FAS 核心 | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v2.0.0/Ast_fas-2.0.0.apk) |
| v1.0.21 | 设置 → 关于新增「检查更新」；应用内下载并调起系统安装器 | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v1.0.21/Ast_fas-1.0.21-debug.apk) |
| v1.0.20 | 恢复玻璃悬浮底栏；Miuix 主题与卡片调整 | [下载](https://github.com/Ast0502/Ast_fas_apk/releases/download/v1.0.20/Ast_fas-1.0.20-debug.apk) |

> 应用内「检查更新」始终读取最新稳定版。`v2.0.1` 和 `v2.0.0-cleanup` 为预发布调试版本，不进入稳定更新通道；历史版本仅用于回退，安装前请确认签名一致。

## 说明

- 本仓库用于分发 Ast_fas 的 APK 安装包及版本更新说明。
- 源码仓库为私有仓库，不对外公开。
