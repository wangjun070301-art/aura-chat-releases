# AURA Chat Official Hot-Update & Release Mirror (v4.1.0)

本仓库为 **AURA Chat** 官方热更新清单与全端安装包（Windows Desktop EXE / Android APK）多源冗余分发镜像，支持国内外网络环境无感自动回退更新。

## 当前版本

- **版本号**：`v4.1.0`（Android `versionCode: 410`）
- **更新内容**：云端漫游表情包与历史记录无限翻页、全盘存储与内存精细治理、百倍极速流畅渲染重构、GitHub / Gitee / 魔搭（ModelScope）三源热更新。

## 四重冗余分发源

客户端按 **Primary → Gitee → ModelScope → GitHub** 顺序自动探测 `latest.json`：

| 源名称 | 清单地址 (`latest.json`) | Windows 安装包 | Android 安装包 |
| :--- | :--- | :--- | :--- |
| **Primary（主站）** | `https://chat.wj070301.top/api/app/version` | `AuraChat.Desktop.exe` | `AuraChat_v4.1.0.apk` |
| **Gitee（国内优先）** | `https://gitee.com/wandering-scholar1/aura-chat-releases/raw/main/latest.json` | Release `v4.1.0` | Release `v4.1.0` |
| **ModelScope（魔搭国内）** | `https://modelscope.cn/models/wangjun070301/aura-chat-releases/resolve/master/latest.json` | 仓库根目录 `AuraChat.Desktop.exe` | 仓库根目录 `AuraChat_v4.1.0.apk` |
| **GitHub（海外优先）** | `https://raw.githubusercontent.com/wangjun070301-art/aura-chat-releases/main/latest.json` | Release `v4.1.0` | Release `v4.1.0` |

## 仓库目录规范

- `latest.json`：全端版本清单与四源下载地址（推送至主分支根目录）。
- `AuraChat.Desktop.exe`：Windows 桌面端单文件可执行程序（GitHub / Gitee 上传至 Release `v4.1.0`，ModelScope 直接上传至 `master` 分支根目录）。
- `AuraChat_v4.1.0.apk`：Android 客户端安装包（GitHub / Gitee 上传至 Release `v4.1.0`，ModelScope 直接上传至 `master` 分支根目录）。
