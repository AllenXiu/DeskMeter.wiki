# DeskMeter

Conky 风格的 **Windows 桌面系统监控小部件**：透明融入壁纸、命令行式纯文本 + 矢量进度条/曲线图、配置驱动（conky.conf，完整 Lua）。

- 仓库：[AllenXiu/DeskMeter](https://github.com/AllenXiu/DeskMeter)（MIT）
- 下载：GitHub Releases（win-x64 自包含单文件，解压即用，无需安装 .NET）
- **变量/系统数据接口参考：[VARIABLES](VARIABLES)**（96 个变量）
- 设计文档：[docs/DESIGN.md](https://github.com/AllenXiu/DeskMeter/blob/dev/docs/DESIGN.md)

## 快速开始

1. 从 [Releases](https://github.com/AllenXiu/DeskMeter/releases) 下载 `DeskMeter-<版本>-win-x64.zip` 并解压
2. 运行 `DeskMeter.exe`——首次启动自动把 `samples/conky.conf` 导入为「默认」配置（配置库位于 `%APPDATA%\DeskMeter\configs`）
3. 托盘图标 →「配置▶」可导入/切换多份配置；「设置…」可改刷新间隔 / 点击穿透 / 显示器 / 开机自启

## 配置

配置即 conky.conf（Lua）：`conky.config` 表定义外观与行为，`conky.text` 定义显示内容，变量语法与 Conky 一致（`$name` / `${name args}`）。完整变量列表见 [变量参考](VARIABLES)。

## 发布流程

推送 `v*` 标签（如 `v0.1.0`）→ GitHub Actions 自动构建、测试、打包并生成 Release。