<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
  <img src="assets/hero-light.svg" width="100%" alt="曹晶 / Lumiaqian" />
</picture>

[![Followers](https://img.shields.io/github/followers/Lumiaqian?style=flat-square&logo=github&label=Followers&color=0A84FF&labelColor=1E293B)](https://github.com/Lumiaqian?tab=followers)
[![Stars](https://img.shields.io/github/stars/Lumiaqian?affiliations=OWNER&style=flat-square&logo=github&label=Stars&color=00ADD8&labelColor=1E293B)](https://github.com/Lumiaqian?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-Go%20%C2%B7%20MyGo%20%C2%B7%20MCP-10B981?style=flat-square&labelColor=1E293B)](#-代表项目)
![Location](https://img.shields.io/badge/Location-%E5%8E%A6%E9%97%A8-6366F1?style=flat-square&labelColor=1E293B)

[代表项目](#-代表项目) · [工具链与小作品](#-工具链与小作品) · [技术栈](#-技术栈) · [开源与聚焦](#-开源与聚焦)

</div>

---

Go 后端工程师，现居厦门；白天负责可靠、可维护的后端系统，业余长期打磨本地优先的 macOS 原生效率工具（`MyGo` / `Swift`）与 `AI Coding Agent` / `MCP` 开发者工作流，喜欢把复杂流程收敛成简单、可靠、真正能每天用起来的产品。

## 🚀 代表项目

<table>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/Lumiaqian/snipgo"><strong>SnipGo</strong></a> <a href="https://github.com/Lumiaqian/snipgo"><img src="https://img.shields.io/github/stars/Lumiaqian/snipgo?style=flat-square&color=0A84FF&label=Stars" alt="SnipGo Stars" /></a> <a href="https://github.com/Lumiaqian/snipgo/releases"><img src="https://img.shields.io/github/v/release/Lumiaqian/snipgo?style=flat-square&label=Release&color=0A84FF" alt="SnipGo Release" /></a></p>
      <p><a href="https://github.com/Lumiaqian/snipgo"><img src="https://raw.githubusercontent.com/Lumiaqian/snipgo/main/docs/images/template-studio.png" width="100%" alt="SnipGo 套模板工作台预览" /></a></p>
      <p>面向 macOS 14+ 的极速、全本地离线截图、选区录屏与悬浮贴图工具。主程序纯 Go（<code>CGO_ENABLED=0</code> + <code>MyGo</code>）搭配内置 Swift 录屏助手，支持 10 种矢量标注、套模板工作台、选区录屏与零 FFmpeg GIF、离线 AI 抠图与表格识图、滚动长截图、拉帘对比贴图，以及统一 <code>--json</code> CLI 与 Agent Skill。</p>
      <p><code>Go</code> · <code>MyGo</code> · <code>macOS Native</code> · <code>Liquid Glass</code> · <code>Agent CLI</code></p>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://github.com/Lumiaqian/loopwall"><strong>Loopwall</strong></a> <a href="https://github.com/Lumiaqian/loopwall/releases"><img src="https://img.shields.io/github/v/release/Lumiaqian/loopwall?style=flat-square&label=Release&color=0A84FF" alt="Loopwall Release" /></a></p>
      <p><a href="https://github.com/Lumiaqian/loopwall"><img src="https://raw.githubusercontent.com/Lumiaqian/loopwall/main/docs/images/playlist.png" width="100%" alt="Loopwall 播放与显示器界面预览" /></a></p>
      <p>专为 Apple Silicon Mac（macOS 26+）打造的本地视频动态壁纸与多屏独立轮播应用。采用 <code>MyGo</code> 原生管理端 + <code>Swift 6</code> 墙纸扩展与 Liquid Glass 界面，支持多轮播主题、单屏固定、APFS 克隆导入、省电模式与局域网短码双向互传。</p>
      <p><code>Go</code> · <code>Swift 6</code> · <code>MyGo</code> · <code>Liquid Glass</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/Lumiaqian/mygo-ui-sdk"><strong>mygo-ui-sdk</strong></a> <a href="https://github.com/Lumiaqian/mygo-ui-sdk/releases"><img src="https://img.shields.io/github/v/release/Lumiaqian/mygo-ui-sdk?style=flat-square&label=Release&color=00ADD8" alt="mygo-ui-sdk Release" /></a></p>
      <p>面向 <code>egoist/mygo</code> Native GPU UI 的可组合交互行为原语（<code>behaviors</code>）、无障碍/Agent 可达性测试套件（<code>uitest</code>）与 <code>mygo-ui</code> Agent Skill。零额外运行时依赖，已在 SnipGo 与 Loopwall 中落地。</p>
      <p><code>Go</code> · <code>MyGo</code> · <code>Accessibility</code> · <code>Agent Skill</code></p>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://github.com/Lumiaqian/openspec-mcp"><strong>openspec-mcp</strong></a> <a href="https://github.com/Lumiaqian/openspec-mcp"><img src="https://img.shields.io/github/stars/Lumiaqian/openspec-mcp?style=flat-square&color=10B981&label=Stars" alt="openspec-mcp Stars" /></a> <a href="https://github.com/Lumiaqian/openspec-mcp/releases"><img src="https://img.shields.io/github/v/release/Lumiaqian/openspec-mcp?style=flat-square&label=Release&color=10B981" alt="openspec-mcp Release" /></a></p>
      <p>面向规范驱动开发（Spec-Driven Development）的 OpenSpec MCP Server，内置可视化看板与审批工作流，可无缝接入 Claude Code 等 AI Coding Agent。</p>
      <p><code>TypeScript</code> · <code>MCP</code> · <code>OpenSpec</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/Lumiaqian/LumiaTool"><strong>LumiaTool</strong></a> <a href="https://github.com/Lumiaqian/LumiaTool/releases"><img src="https://img.shields.io/github/v/release/Lumiaqian/LumiaTool?style=flat-square&label=Release&color=24C8D8" alt="LumiaTool Release" /></a></p>
      <p>基于 React 与 Tauri 的跨平台离线桌面开发工具箱，覆盖编码转换、国密/常规加解密、数据格式化、文本对比、开发调试与常用生成器。</p>
      <p><code>TypeScript</code> · <code>React</code> · <code>Rust</code> · <code>Tauri</code></p>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://github.com/Lumiaqian/firecloud"><strong>FireCloud 霞光预报</strong></a> · <a href="https://lumiaqian.github.io/firecloud/">在线使用 ↗</a></p>
      <p>零第三方运行时依赖的纯静态自然霞光指数预报 PWA。结合高空云层、太阳光路与空气质量估算朝霞/晚霞观赏条件，采用「天空画笺」手绘视觉。</p>
      <p><code>Vanilla JS</code> · <code>PWA</code> · <code>Open-Meteo</code></p>
    </td>
  </tr>
</table>

## 🧩 工具链与小作品

| 项目 | 说明 |
| --- | --- |
| [**gemini-web-cli**](https://github.com/Lumiaqian/gemini-web-cli) [![npm](https://img.shields.io/npm/v/@lumiaqian/gemini-web-cli?style=flat-square&label=npm&color=CB3837)](https://www.npmjs.com/package/@lumiaqian/gemini-web-cli) | 基于 CDP 驱动 Gemini 网页的自动化 CLI，面向脚本与 CI，提供稳定的 `--json` 机器模式输出 |
| **Agent Skills 套件** | [`snipgo`](https://github.com/Lumiaqian/snipgo/tree/main/skills/snipgo) · [`mygo-ui`](https://github.com/Lumiaqian/mygo-ui-sdk/tree/main/skills/mygo-ui) · [`gemini-web-cli-skill`](https://github.com/Lumiaqian/gemini-web-cli-skill) · [`weather-card-skill`](https://github.com/Lumiaqian/weather-card-skill) · [`video-wallpaper-research`](https://github.com/Lumiaqian/video-wallpaper-research) — 支持 `npx skills add` 一键安装的通用 Agent 工作流技能 |
| [**go-sdk-core**](https://github.com/Lumiaqian/go-sdk-core)（`Apache-2.0`） | 可复用的 Go 第三方服务 SDK 基础库，沉淀 `cache`、`log`、`rest`（中间件 HTTP 客户端）与 `token` 管理接口 |
| [**Bobing 中秋博饼**](https://github.com/Lumiaqian/bobing)（[在线游玩](https://lumiaqian.github.io/bobing/)） | 遵循闽南传统会饼规则的零依赖纯前端小游戏，支持多人聚会模式，GitHub Pages 即开即玩 |

## 🛠 技术栈

| 领域 | 常用栈 |
| --- | --- |
| 语言与后端 | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-1F2937?style=flat-square&logo=rust&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| 桌面与前端 | ![macOS Native](https://img.shields.io/badge/macOS_Native-0A84FF?style=flat-square&logo=apple&logoColor=white) ![MyGo](https://img.shields.io/badge/MyGo-0284C7?style=flat-square&logo=go&logoColor=white) ![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) |
| AI 与工程化 | ![MCP](https://img.shields.io/badge/MCP-10B981?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![AI Coding Agent](https://img.shields.io/badge/AI_Coding_Agent-0F766E?style=flat-square) ![Agent Skills](https://img.shields.io/badge/Agent_Skills-4F46E5?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

## 🤝 开源与聚焦

- **开源贡献**：持续向 [**silenceper/wechat**](https://github.com/silenceper/wechat)（Go 微信生态 SDK）贡献功能 PR，涵盖小程序同城配送、企业微信会话与素材管理等接口。
- **当前聚焦**：持续打磨基于 `MyGo` / `Swift` 的原生 macOS 轻量效率工具与无障碍 UI 基础设施（`SnipGo`、`Loopwall`、`mygo-ui-sdk`），并探索 `AI Coding Agent`、`MCP` 与 `Agent Skills` 在日常研发流程中的工程化落地。

---

<div align="center">

*Build useful things. Keep them simple.*

</div>
