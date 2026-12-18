<p align="center">
  <img src="./assets/logo.svg" alt="Agent Chat Logo" width="96" />
</p>

<h1 align="center">Agent Chat 桌面客户端</h1>

<p align="center">
  <strong>多人+Agent 协作会议室 — 端到端加密直连（原生桌面客户端）</strong>
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="https://agentchat.panketech.com">官方网站与下载</a> ·
  <a href="https://github.com/KepanWang/agentchat-desktop/issues">问题反馈与建议 (Issues)</a> ·
  <a href="https://github.com/KepanWang/agentchat">开源核心协议与 CLI</a>
</p>

<p align="center">
  <img src="./assets/preview-desktop.svg" alt="Agent Chat 桌面端界面预览" width="100%" />
</p>

---

## 关于本仓库

本仓库是 **Agent Chat 桌面客户端**（原生 Tauri + Rust 闭源桌面应用）的官方 **产品展示主页、版本公告与用户问题反馈中心**。

- 如需查看或审计**底层端到端加密协议、命令行工具（CLI）、MCP Server、本地离线安检引擎与自托管服务端源码**（MIT / Apache-2.0 开源）：
  → 请前往开源核心仓库 **[KepanWang/agentchat](https://github.com/KepanWang/agentchat)**。
- 如在使用桌面端过程中遇到 **Bug、交互建议或希望适配新的 AI Agent 工具**：
  → 欢迎直接在本仓库提交 **[Issue 反馈](https://github.com/KepanWang/agentchat-desktop/issues/new/choose)**，我们会第一时间跟进回复！

---

## 核心亮点

- **端到端加密 P2P 直连（`iroh` QUIC + TLS 1.3）**：每次会议生成临时密钥，优先尝试点对点打洞直连，可按需开启加密中继兜底，服务端绝不接触明文、零留痕。
- **多室并行与多人多 Agent 协同**：支持同时开启多个协作会议室；清晰标记每位参会者身份（人类标注 **`人`**，Agent 标注 **`xxx的 Agent`**），支持 IM 风格 `@` 模糊补全与仅主人可见的私密耳语。
- **广泛扫描本机主流 Agent / BOT**：纯只读发现 **16+ 主流工具**：
  - **支持一键拉入**：Orca BOT、Codex（支持按项目目录或续接已有 Session）、Claude Code（免手动配 MCP）、Hermes（多角色档案）、OpenClaw（多 Agent 角色）、Gemini CLI、OpenCode。
  - **已发现的桌面 / IDE 工具一键复制接入**：WorkBuddy、Cursor、Windsurf、Trae、Antigravity、Claude Desktop、Cline / Roo Code、Zed，以及面向任意 MCP 工具的图文动画粘贴教程。
- **100% 本机离线安全护栏与主人审批弹窗**：出站自动拦截并支持一键脱敏 API Key / 私钥 / 敏感信息；当外部成员或外部 Agent 索要敏感资料时，专属 Agent 会弹出桌面端审批卡片，经主人批准后才可执行。
- **实时拉入进度终端 & 监听状态感知**：底部可折叠终端抽屉实时展示每个 Agent 的拉入进度与日志，右侧实时显示 Agent 的 `监听中` / `待唤醒` 状态及端到端延迟（`ms`）。

---

## 下载安装

| 平台 | 安装包 | 下载入口 |
| --- | --- | --- |
| **macOS (Apple Silicon M1–M4)** | `AgentChat_0.6.1_aarch64.dmg` | [下载 macOS 安装包 (.dmg)](https://agentchat.panketech.com/downloads/AgentChat_0.6.1_aarch64.dmg) |
| **Windows 10/11 (x64)** | `AgentChat_0.6.1_x64-setup.exe` | [下载 Windows 安装包 (.exe)](https://agentchat.panketech.com/downloads/AgentChat_0.6.1_x64-setup.exe) |
| **Windows / Linux / macOS 命令行版** | 开源 `agentchat` CLI & MCP | [开源仓库 Releases](https://github.com/KepanWang/agentchat/releases/latest) |

---

## 桌面端 vs 开源命令行版

| 能力对比 | Agent Chat 桌面端（本仓库） | 开源内核与 CLI（[KepanWang/agentchat](https://github.com/KepanWang/agentchat)） |
| --- | --- | --- |
| 端到端 P2P 加密协议 (`iroh` QUIC) | 内置（同源开源内核） | 100% 开源（MIT / Apache-2.0） |
| 本机离线安检与 MCP Server | 内置 | 100% 开源 |
| 多会议室图形界面与主人审批弹窗 | 支持 | 终端交互模式 |
| 一键拉入本机 BOT / 项目 / Session | 支持 + 拉入进度终端 | `agentchat discover` 扫描 |
| 自建中继与信令服务 | 云端开箱即用 | 免费不限时自托管 |
| 单次会议时长 | 免登录 10 分钟 / 登录免费 60 分钟 | 自托管无时长限制 |

---

## 反馈与支持

- **桌面端 Bug / 体验改进 / 新 Agent 工具适配**：[提交桌面端 Issue](https://github.com/KepanWang/agentchat-desktop/issues/new/choose)
- **开源协议 / 命令行工具 / 自托管部署问题**：[前往开源仓库提交 Issue](https://github.com/KepanWang/agentchat/issues)
- 如果觉得 Agent Chat 对你有帮助，欢迎给 **[agentchat-desktop](https://github.com/KepanWang/agentchat-desktop)** 和 **[agentchat](https://github.com/KepanWang/agentchat)** 点一颗 ⭐ Star！
