# Delta Auto Tools 项目概览

Delta Auto Tools 1.1.0 是面向《三角洲行动》玩家的 Windows x64 桌面工具。主窗口默认使用夜航黑标，可切换到战地控制台。配置方案保存七项工具设置，可在运行时切换。参见 [桌面配置](https://github.com/IZRINO/delta-auto-tools/blob/master/src-tauri/tauri.conf.json)、[主窗口](https://github.com/IZRINO/delta-auto-tools/blob/master/src/App.tsx) 和 [配置系统](systems--profile-system)。

## 项目定位

- 局内辅助包括摩斯密码、指纹密码、计时器、计数器、连发器和识别触发。
- 特勤处调度制作、军需处子弹兑换、限时商品检查和交易行购买。
- 实用小工具包括自动全自动和爆破下包进度。息屏提供本机视觉遮罩，攻略页内嵌站点 WebView。参见 [功能索引](features)。

## 技术栈

| 层级 | 技术 |
|------|------|
| 桌面框架 | Tauri `2.11.5`，前端 `@tauri-apps/api` `2.11.1` |
| 前端 | React `19.2.8`、TypeScript `~6.0.3`、Vite `8.2.2` |
| 后端 | Rust，edition `2021` |
| 包管理 | Bun |
| 样式与交互 | Tailwind CSS `4.3.3`、daisyUI `5`、Radix UI headless |
| 截屏与 OCR | `xcap`、Windows Graphics Capture（WGC）、`Windows.Media.Ocr` |
| 原生输入与音频 | `enigo`、`willhook`、`rodio` |
| 自动更新 | `tauri-plugin-updater` |

依赖声明见 [package.json](https://github.com/IZRINO/delta-auto-tools/blob/master/package.json) 和 [Cargo.toml](https://github.com/IZRINO/delta-auto-tools/blob/master/src-tauri/Cargo.toml)，截屏与 OCR 的调用边界见 [系统架构](overview--architecture)。

## 快速导航

- 新手上手见 [快速开始](overview--getting-started)
- 整体架构见 [系统架构](overview--architecture)
- 项目术语见 [术语表](overview--glossary)
- 各功能模块见 [功能](features)
- 底层系统见 [系统](systems)
- 发布流程见 [部署与发布](deployment)

## 仓库信息

- GitHub: [IZRINO/delta-auto-tools](https://github.com/IZRINO/delta-auto-tools)
- 当前版本: [1.1.0](https://github.com/IZRINO/delta-auto-tools/blob/master/docs/releases/v1.1.0.md)
- 许可证: [GPL-2.0-or-later](https://github.com/IZRINO/delta-auto-tools/blob/master/LICENSE)
- 平台: Windows (x64)
