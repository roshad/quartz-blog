---
tags:
title: ADE
date created: 261225
date modified: 261225
share: true
---
= Agent Development Environment
通用ADE


| 工具             | 技术栈                           | 外壳自身额外内存（估算 / 实测）              | 关键说明                                                                                                           |
| :------------- | :---------------------------- | :----------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **Orca**（对照）   | Electron + 内置浏览器/编辑器 + 终端守护进程 | 常见 **500 MB – 1.8 GB+**        | 社区实测长时间运行后，8 个 Orca 进程合计可占约 1.8 GB 私有内存，部分版本还出现过 `orca-terminal-daemon` 单进程涨到 300–400 MB+ 不释放的问题。              |
| **Coffee CLI** | Tauri + Rust + 系统 WebView     | 约 **50 – 200 MB**（典型 Tauri 量级） | 复用系统 WebView2 而非自带整套 Chromium，安装包约 19 MB，并针对窗口失焦做了渲染内存优化；开越多终端/长对话标签，WebView 渲染进程占用会相应上涨。                      |
| **PandaCode**  | Tauri 2 + Rust + 系统 WebView   | 同上                             | 内置了中央内存治理器，自动释放闲置大缓冲区，并对传入 MCP 数据设了 64 MiB 的共享内存上限以防膨胀。                                                        |
| **Jockey**     | Tauri 2 + Rust + SolidJS      | 同上                             | 前端采用无虚拟 DOM 的 SolidJS，UI 层本身较轻；但取消对话时默认会保留 Agent 进程热驻留（warm），多开角色时会增加后台常驻内存。                                   |
| **Herdr**      | 纯 Rust 终端复用器（TUI）             | 约 **10 – 40 MB**               | 单个约 10 MB 的纯 Rust 可执行文件，无 Electron 也无 WebView，开销接近 `tmux`，主要随窗格数和滚动历史缓冲增长（注意不要额外装引入浏览器渲染的 `herdr-browser` 插件）。 |