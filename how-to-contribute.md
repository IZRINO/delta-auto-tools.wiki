# 如何贡献

## 工作认领

Issues 使用 GitHub Issues 跟踪，通过 `gh` CLI 读写。项目使用 `needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix` 五类分流标签。[标签定义](https://github.com/IZRINO/delta-auto-tools/blob/master/docs/agents/triage-labels.md)

认领工作时，查找标记为 `ready-for-agent` 或 `ready-for-human` 的 issue。开始前完整阅读 issue，并评论说明你正在认领。

## PR 流程

1. 从 `master` 创建分支。
2. 提交聚焦的改动，commit message 使用中文。
3. 请求 review 前运行 `bun run check`，在 PR 中列出验证结果和已知失败项。
4. 向 `master` 发起 PR，说明改动目的和受影响行为。

## 完成定义

- Windows 质量门禁以 `bun run check` 为准。涉及打包或生产入口时另跑 `bun run build` 或对应桌面构建。[测试](how-to-contribute--testing)
- 新增自定义 Tauri command 时注册到 `generate_handler![]`。新增 core/plugin 前端调用时按窗口配置精确权限。[开发流程](how-to-contribute--development-workflow#tauri-command-%E6%A3%80%E6%9F%A5%E6%B8%85%E5%8D%95)
- 修改 settings 时同步 serde 和 TypeScript 字段。UI 改动分别遵循夜航黑标、战地控制台的规则。[模式与约定](how-to-contribute--patterns-and-conventions) · [设计系统](https://github.com/IZRINO/delta-auto-tools/blob/master/DESIGN.md)

## 开发文档

- [开发流程](how-to-contribute--development-workflow)
- [测试](how-to-contribute--testing)
- [调试](how-to-contribute--debugging)
- [模式与约定](how-to-contribute--patterns-and-conventions)
- [工具链](how-to-contribute--tooling)
