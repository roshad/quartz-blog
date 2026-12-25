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
通用ADE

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
