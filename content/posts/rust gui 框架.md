---
tags:
title: rust gui 框架
date created: 261219
date modified: 261220
share: true
---
https://www.bilibili.com/video/BV1oehP6WEea/?spm_id_from=333.1387.favlist.content.click&vd_source=29547207509dca65531310d43c598525
https://blog.wybxc.cc/blog/rust-gui-survey-2026/
- https://github.com/roshad/Ro-s-ChronoTrace 用egui试了，内存占用200，只少了100MB。
### 一、 评测规则与 2026 年新变量
- **统一考题**：制作一个**二维码生成器**（文本框输入文字 → Rust 后端实时生成并显示二维码）。这个任务精准踩中 GUI 框架最易翻车的两个痛点：**中文输入法（IME）合成器兼容**，以及**图片数据到界面纹理的传递**。
- **评分维度**：除了“能不能做出来”，还评估屏幕阅读器（辅助功能/无障碍）以及主观可用性（状态管理、样式、脚手架复杂度、编辑器/LSP 体验）。
- **测试基准**：以 macOS 为主，Windows 专属框架开虚拟机测。
- **2026 新变化**：引入编码代理（Codex / Claude）——作者自己搞不定的框架，如果 AI 能写出正确代码，也给可用性加分。
### 二、 最终结论：推荐梯队
| **定位**         | **代表框架**                                         | **核心评价**                                                                                                                           |
| -------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| **双王座（综合最优）**  | **Slint**（保留模式） <br><br>**egui**（即时模式）           | API 摩擦少，IME 和无障碍都扎实。Slint 类似 Rust 版 Qt（有专用 DSL、支持多平台，但半商用授权可能劝退部分人）；<br>egui 0.34 默认后端已切到 wgpu，中文需手动加载 CJK 字体，是 wgpu 系里首个无障碍达标的框架。 |
| **原生壳路线**      | **Crux** + SwiftUI <br>**Rinf** + Flutter        | Rust 管核心逻辑，原生壳管界面，IME 和无障碍体验降维打击。Rinf（Actor 模型 + 异步流）比 `flutter_rust_bridge` 的状态管理更地道。                                             |
| **WebView 路线** | **Dioxus<br>**Tauri** + `tauri-specta`           | 借系统 WebView 白捡 IME 和无障碍，代价是内存占用和 IPC 摩擦。`tauri-specta` 解决了以往批评的 IPC 类型安全痛点；Dioxus 类似 React，但团队近期重心转向自研 HTML/CSS 渲染引擎。              |
| **潜力股（差一口气）**  | **Freya**、**Floem**、**Iced**、**Relm4**、**Xilem** | API 设计讨喜，但欠缺 IME 或无障碍支持。若补齐短板，前途可期。                                                                                                |
### 三、 其他重点框架实测速览
- **值得关注的底层/跨平台框架**
    - **Masonry**：用来构建 GUI 框架的底层框架，意外地成为除 egui 外纯 Rust 框架里 IME 和屏幕阅读器**全正常**的代表。
    - **FLTK**：诞生近 30 年的老前辈（Rust 绑定直接打包上游源码），界面复古但能力齐全，接入 `AccessKit` 只需两行代码。
    - **wxDragon / WinSafe / Cacao**：分别绑定 wxWidgets、Win32、macOS AppKit，体验意外干净，IME 与辅助功能表现良好（后两者限单平台）。
    - **Qt (`cxx-qt` / `qmetaobject`)**：能力成熟、IME 和无障碍没问题，但 C++ 环境配置坑多，作者折腾了 1 小时才跑通，且图片只能靠 data URL 传递。
- **槽点与短板明显的框架**
    - **GPUI**（Zed 编辑器底层）：2026 年仍无内置文本输入组件，需复制 780 行示例代码；GitHub 示例与 crates.io 版本对不上，IME 删改还会数组越界 panic。
    - **Xilem**（建在 Masonry 上）：未暴露设置输入字体的接口，导致文本框中文显示不出来。
    - **Floem**（Lapce 底层）：语法简洁，但项目快两年没发新版本，IME 完全不可用、无障碍也读不了。
    - **Iced**：Elm 架构写小项目舒服，但大项目里组件内部状态被迫提升到全局 Model，容易出现抽象泄漏。
    - **Freya**：脱离 Dioxus 自研，Skia 后端支持直接从 RGBA 创建图片，IME 正常但无障碍不行。
    - **Cushy**：代码极简，`image` crate 可直接转纹理，但停更在 2024 年，IME 看不到中间态且无无障碍。
    - **GTK3 / GTK4**：GTK3 已停更且无 IME；GTK4 IME 正常，但两代屏幕阅读器都识别不了窗口。
    - **Azul**：没上 crates.io，生成绑定后 `rust-analyzer` 认不出，甚至**读不了系统字体**。
    - **Makepad**：转型宣传为“AI 加速的开发环境”，文档缺失、Git 标签混乱（甚至存在同名 tag），IME 看不到组合态。
    - **Ribir**：全场代码量最少，但宏语法非常晦涩、文档与实现不符，传错格式会让 GPU 渲染器崩溃。
    - **Dear ImGui / Kas / LVGL / Blinc / Rui / Rose 等**：要么偏向特定场景（如嵌入式 LVGL 需配虚拟键盘），要么普遍存在不支持中文字体、IME 缺失、无障碍不可用或版本久未更新等问题。
- **未进正赛 / 淘汰项**
    - **纯 Web 框架**：Leptos、Dominator 等不提供桌面打包。
    - **非 GUI 库混入**：SDL3、WebRender、Tiny File Dialogues、KitTest（测试框架）。
    - **编译失败/已废弃**：如 `Pex`（macOS 编译失败）、`FUI`（不支持 macOS）以及某个已删库废弃的框架（作者原话：“Rust 真的不适合做 UI 框架”）。
### 四、 核心观察与彩蛋
1. **渲染生态趋势**：`wgpu` 正在成为 Rust 图形渲染的事实标准；框架之间存在明显的思想谱系（相互借鉴）。
2. **GUI 设计哲学**：作者认为 GUI 本质是“组合的学科”（组件与组件、组件与状态、状态与状态）。即便 2026 年编码代理普及，代码可读性不再是唯一门槛，框架作者也不该以此为借口放弃 API 美学和低摩擦体验。
3. **磁盘占用彩蛋**：整个横评项目在磁盘上一共吃掉了 **94GB** 空间。单个项目体积最大的是 **GPUI（5.7GB）**，最小的是 **`windows-rs`（213MB）**。