---
tags:
title: ADE
date created: 261225
date modified: 261225
share: true
---
= Agent Development Environment, 智能体开发环境
- 定义：人调度、监督和审查多个 Agent 并行干活，
	- 典型特征包括常驻多任务侧边栏、Git Worktree 隔离开发、内置 Diff 审查以及后台异步执行等。

# 小组讨论功能
- 临时将专家拉入群聊 [[Orca叫专家的操作方案|Orca叫专家的操作方案]]

| 对比维度           | Pi（+ 社区扩展）                                  | Herdr                                                            | Orca                                                         | Claude Code                                | Codex                                                                           |
| :------------- | :------------------------------------------ | :--------------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------- | :------------------------------------------------------------------------------ |
| **小组讨论机制**     | 现成的委员会/辩论扩展（`/team`、`/council`、`pi-debate`） | 通过 CLI 原语（`prompt` / `wait` / `read`）配合自定义 Skill 组装多轮互调          | 内置 **Orca Bots + Orchestration** 统括派活/互审，也可用 `orca` CLI 反向驱动 | 原生 **Agent Teams**，支持平级成员通过点对点邮箱直接互怼与共享任务板 | 靠跨线程工具（`send_message_to_thread` / `wait_threads` / `read_thread`）+ Skill 模拟多轮互审 |
| **状态同步可靠性**    | 高（同进程/同 SDK 调度，结构化返回）                       | 分层：Pi/OMP/OpenCode 等 6 种有原生 Hook 最稳；Claude Code/Codex 等靠屏幕解析偶有误判 | 高（内置结构化完成报告与 `check --ack` 确认机制，支持 `--json` 输出）              | 高（原生邮箱通信与共享任务状态同步，结构化调度）                   | 高（原生工具回调与 `wait_agent` / `wait_threads` 等待机制，状态明确）                              |
| **对非代码讨论的契合度** | **高**（轻量、不强依赖 Git 仓库，背单词/方案决策很顺手）           | **中**（不强制绑定 Worktree，但需自己写 Skill 控轮次）                            | **偏低**（核心围绕 Git Worktree 和代码 Diff，纯文字讨论偏重）                   | **中**（不强绑定 Git 仓库）                         | **中偏高**（桌面端支持无项目对话与侧边栏长期保存；但需写 Skill 约束轮次）                                      |
# 通用ADE比较

| 工具                                                                          | GitHub 星数 | 技术栈                           | 外壳额外内存 (MB) | 关键说明                                                                 |
| :-------------------------------------------------------------------------- | --------: | :---------------------------- | ----------: | :------------------------------------------------------------------- |
| [Orca](https://github.com/stablyai/orca)                                    |    210300 | Electron + 内置浏览器/编辑器 + 终端守护进程 |        1000 | 社区实测长跑后多进程可达 1.8 GB 私有内存，部分版本存在终端守护进程不释放问题。                          |
| [Herdr](https://github.com/herdrdev/herdr)                                  |     56300 | 纯 Rust 终端复用器（TUI）             |          25 | 纯 Rust 单文件无 WebView，开销接近 `tmux`（不装浏览器插件即可保持极轻）。                      |
| [cmux](https://github.com/manaflow-ai/cmux)                                 |     29300 | 基于 Ghostty 的原生终端              |          30 | 垂直标签页 + Agent 状态通知，无 Electron 壳，但仅支持 macOS。                          |
| [Vibe Kanban](https://github.com/BloopAI/vibe-kanban)                       |     29100 | Rust 后端 + 本地 Web 看板           |          80 | 通过 `npx vibe-kanban` 启动，复用现有浏览器，支持 10+ 种 CLI 与看板任务流。                 |
| [Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) |     16200 | Electron + TypeScript + 手机伴侣端 |         800 | 定位最像 Orca，支持 35+ Agent 与 PR/CI 自动闭环，同样较吃内存。                          |
| [Claude Squad](https://github.com/smtg-ai/claude-squad)                     |      9000 | TUI + `tmux` + Git Worktree   |          20 | 轻量终端多开，支持 Claude Code、Codex、OpenCode 等；依赖 `tmux`，偏向 macOS/Linux/WSL。 |
| [Emdash Classic](https://github.com/generalaction/emdash)                   |      6400 | Electron 桌面端                  |         700 | 跨平台支持本地与 SSH 远程并行 Worktree，支持 Claude Code、Codex、OpenCode 等。          |
| [PandaCode](https://github.com/aicodeking/pandacode)                        |      1700 | Tauri 2 + Rust + 系统 WebView   |         120 | 内置内存治理与 MCP 共享内存上限，支持同屏平铺最多 6 个对话、看板与 GitHub 视图。                     |
| [Agent Deck](https://github.com/asheshgoplani/agent-deck)                   |      1400 | 单一 Go 二进制 TUI + 可选 Web UI     |          25 | 原生支持 Pi、OMP、Codex、Claude Code、OpenCode 会话分叉与交接；Windows 需在 WSL 下用。    |
| [Coffee CLI](https://github.com/edison7009/Coffee-CLI)                      |       229 | Tauri + Rust + 系统 WebView     |         120 | 复用系统 WebView2、安装包轻，支持中文与对话/终端双模式切换。                                  |
