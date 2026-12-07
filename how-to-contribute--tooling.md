# 工具链

## 构建工具

### Vite

前端使用 Vite 8.2.2、`@vitejs/plugin-react` 6.1.0 与 `@tailwindcss/vite` 4.3.3。开发服务器使用端口 1420，`strictPort` 开启，占用时直接报错。构建入口为 `index.html` 和 `blackmark-demo.html`。[依赖声明](https://github.com/IZRINO/delta-auto-tools/blob/master/package.json) · [Vite 配置](https://github.com/IZRINO/delta-auto-tools/blob/master/vite.config.ts)

### TypeScript

TypeScript `~6.0.3` 开启 strict 模式。`bun run build` 执行 `tsc && vite build`。TypeScript 和 Vite 将 `@/` 映射到 `src/`。[TypeScript 配置](https://github.com/IZRINO/delta-auto-tools/blob/master/tsconfig.json) · [构建脚本](https://github.com/IZRINO/delta-auto-tools/blob/master/package.json)

### Tailwind CSS v4

Tailwind v4 采用 CSS-first 配置。`src/App.css` 加载 daisyUI，提供语义 token 和 `@theme inline` 映射。夜航黑标另用 `src/blackmark-shell.css`。[全局 CSS](https://github.com/IZRINO/delta-auto-tools/blob/master/src/App.css) · [黑标样式](https://github.com/IZRINO/delta-auto-tools/blob/master/src/blackmark-shell.css)

### Bun

Bun 管理依赖和项目脚本。`bun install --frozen-lockfile` 按 `bun.lock` 安装。[锁文件](https://github.com/IZRINO/delta-auto-tools/blob/master/bun.lock)

`bun run check` 调用 `scripts/check.ps1`，其中 Vitest 和 V8 coverage 通过 `node` 执行。Windows CI 安装 Node.js 24，使用 Bun 安装依赖。[门禁脚本](https://github.com/IZRINO/delta-auto-tools/blob/master/scripts/check.ps1) · [CI 工作流](https://github.com/IZRINO/delta-auto-tools/blob/master/.github/workflows/ci.yml)

### Tauri 2

Tauri CLI 通过 `bun run tauri` 调用。桌面调试在管理员 PowerShell 运行 `bun run tauri dev`。前端权限按主窗口、本地 overlay、攻略远程 WebView 与利润回退远程 WebView 划分。[Tauri 配置](https://github.com/IZRINO/delta-auto-tools/blob/master/src-tauri/tauri.conf.json) · [Capability 列表](reference--configuration#capabilities)

## Rust 工具链

### Cargo

crate 名为 `delta-auto-tools`，库名为 `delta_auto_tools_lib`。本地合并前运行 `bun run check`，单项 Rust 命令见测试页。[Rust manifest](https://github.com/IZRINO/delta-auto-tools/blob/master/src-tauri/Cargo.toml) · [测试](how-to-contribute--testing#rust-%E6%B5%8B%E8%AF%95)

### 关键 Rust 依赖

- `willhook`：全局键盘钩子（WH_KEYBOARD_LL）
- `xcap`：屏幕截取和显示器枚举
- `windows` / `windows-sys`：WGC、Windows.Media.Ocr、Win32 API
- `enigo`：鼠标和键盘输入模拟
- `rodio`：音频播放
- `image`：图像处理（模板匹配、颜色采样）
- `tauri` 2 及插件：dialog、opener、window-state、updater、process

## PM2

PM2 配置包含 `delta-auto-tools-1420` 和 `delta-auto-tools-tauri`。前者运行 Vite，后者等端口 1420 可用后调用 `bun run tauri dev --no-dev-server`。[PM2 配置](https://github.com/IZRINO/delta-auto-tools/blob/master/ecosystem.config.cjs) · [端口等待脚本](https://github.com/IZRINO/delta-auto-tools/blob/master/scripts/wait-for-port.cjs)

## 发布脚本

| 脚本 | 用途 |
|------|------|
| [build-release.ps1](https://github.com/IZRINO/delta-auto-tools/blob/master/scripts/build-release.ps1) | 从用户目录读取密钥并构建签名安装包 |
| [check.ps1](https://github.com/IZRINO/delta-auto-tools/blob/master/scripts/check.ps1) | 本地与 GitHub Actions 共用的 Windows 质量门禁 |
| [generate-latest-json.ps1](https://github.com/IZRINO/delta-auto-tools/blob/master/scripts/generate-latest-json.ps1) | 在 PowerShell 7 中生成更新器清单 |
| [setup-update-key.ps1](https://github.com/IZRINO/delta-auto-tools/blob/master/scripts/setup-update-key.ps1) | 首次生成 Tauri 签名密钥并登记公钥 |

## UI 组件

基础组件保留 Radix headless 行为。战地控制台使用 daisyUI class 与 Remix Icon，夜航黑标 dock 使用自制 SVG。[组件目录](https://github.com/IZRINO/delta-auto-tools/tree/master/src/components/ui) · [设计系统](https://github.com/IZRINO/delta-auto-tools/blob/master/DESIGN.md)

## Codegraph

存在本地 `.codegraph/` 索引时，可用 `codegraph explore "<符号>"` 查源码与调用关系。[仓库约定](https://github.com/IZRINO/delta-auto-tools/blob/master/AGENTS.md)
