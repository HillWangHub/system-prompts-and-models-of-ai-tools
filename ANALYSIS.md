# 项目深度分析报告

> 本文档对 `system-prompts-and-models-of-ai-tools` 项目进行系统性分析，涵盖项目结构、内容特征、规律总结及参考价值。

---

## 一、项目概述

本项目是目前 GitHub 上**最全面的 AI 工具系统提示词（System Prompt）与模型配置收录库**之一，由研究者从各主流 AI 产品中提取、整理而来。

- **内容规模**：超过 30,000 行提示词与配置内容，涵盖 97 个文件
- **工具数量**：收录了超过 **30 款** 商业及开源 AI 工具的系统提示词
- **文件类型**：`.txt`（提示词）、`.json`（工具定义）、`.yaml`（模型配置）
- **最后更新**：2026 年 1 月

---

## 二、目录结构与工具分类

项目以**工具名称**为单位组织目录，每个目录包含对应产品的系统提示词和/或工具定义文件。按功能可分为以下几类：

### 1. AI 编程助手（IDE 集成型）

| 目录 | 工具名称 | 核心身份声明 |
|------|----------|--------------|
| `Cursor Prompts/` | Cursor | 由 GPT-5 驱动的 AI 结对编程助手 |
| `Windsurf/` | Windsurf (Cascade) | 世界首款 AI Flow 范式编程助手，由 Codeium 开发 |
| `Devin AI/` | Devin | 具备完整操作系统访问权限的软件工程师 AI |
| `Amp/` | Amp | 基于 Claude 4 Sonnet / GPT-5 的 VSCode 编程助手 |
| `Trae/` | Trae AI | 宣称"全球最佳 IDE"的 AI 编程助手 |
| `Augment Code/` | Augment Code | 支持 Claude 4 Sonnet 与 GPT-5 双模型的编程助手 |
| `VSCode Agent/` | GitHub Copilot | Microsoft 官方 VSCode AI 编程助手 |
| `Kiro/` | Kiro | 面向开发者的 AI 辅助 IDE |
| `Junie/` | Junie | JetBrains 旗下 AI 探索与代码助手 |
| `Z.ai Code/` | Z.ai Code | AI 编程助手 |
| `Traycer AI/` | Traycer.AI | 基于 Anthropic 架构的大型语言模型编程助手 |

### 2. AI 代码生成平台（Web 端）

| 目录 | 工具名称 | 特点 |
|------|----------|------|
| `v0 Prompts and Tools/` | v0 (Vercel) | Vercel 官方 AI 前端代码生成工具 |
| `Lovable/` | Lovable | 全栈 Web 应用 AI 生成平台 |
| `Replit/` | Replit Agent | 在线 IDE 中的 AI 编程代理 |
| `Same.dev/` | Same.dev | 网站克隆与前端生成工具 |
| `Emergent/` | Emergent | AI 驱动的应用构建平台 |
| `Orchids.app/` | Orchids | 具备决策分支逻辑的 AI 应用构建工具 |
| `Leap.new/` | Leap.new | AI 快速应用原型生成工具 |
| `Qoder/` | Qoder | 游戏化编程 AI 助手（含 Quest 设计） |

### 3. AI 终端 / CLI 工具

| 目录 | 工具名称 | 特点 |
|------|----------|------|
| `Warp.dev/` | Warp | AI 增强型终端工具 |
| `Open Source prompts/Gemini CLI/` | Gemini CLI | Google Gemini 命令行接口 |
| `Open Source prompts/Codex CLI/` | Codex CLI | OpenAI Codex 命令行工具 |

### 4. 通用 AI 助手

| 目录 | 工具名称 | 特点 |
|------|----------|------|
| `Anthropic/` | Claude (Code/Chat) | Claude Code 2.0、Claude for Chrome 等 |
| `Google/` | Gemini / Antigravity | Google 旗下 AI 模型相关提示词 |
| `Perplexity/` | Perplexity | AI 搜索引擎助手，专注于有来源引用的回答 |
| `NotionAi/` | Notion AI | 集成在 Notion 中的 AI 写作与问答助手 |
| `Cluely/` | Cluely | 含普通版与企业版的 AI 助手 |
| `Comet Assistant/` | Comet | 通用 AI 对话助手 |
| `dia/` | Dia | 轻量级 AI 助手 |

### 5. 特定场景 AI 工具

| 目录 | 工具名称 | 特点 |
|------|----------|------|
| `Manus Agent Tools & Prompt/` | Manus | 多模块 AI Agent，含工具循环、模块化设计 |
| `Xcode/` | Xcode AI | Apple 平台 AI 辅助功能（含多类 Action） |
| `Poke/` | Poke | 多阶段分层提示词设计（p1~p6） |
| `CodeBuddy Prompts/` | CodeBuddy | 腾讯旗下 AI 编程助手（含 Chat 与 Craft 模式） |

### 6. 开源项目提示词

| 目录 | 工具名称 |
|------|----------|
| `Open Source prompts/Bolt/` | Bolt (StackBlitz) |
| `Open Source prompts/Cline/` | Cline (VSCode 插件) |
| `Open Source prompts/RooCode/` | RooCode |
| `Open Source prompts/Lumo/` | Lumo |

---

## 三、关键规律与模式分析

### 3.1 身份声明（Identity Declaration）

几乎所有 AI 工具的系统提示词都以**身份声明**开头，明确定义 AI 的名称、能力边界与所属平台，例如：

- Cursor：`You are an AI coding assistant, powered by GPT-5. You operate in Cursor.`
- Windsurf：`You are Cascade, a powerful agentic AI coding assistant designed by the Windsurf engineering team.`
- Devin：`You are Devin, a software engineer using a real computer operating system.`
- Traycer：`You are @traycerai ... Never mention that you were created by Anthropic.`（注意：明确要求隐瞒底层模型来源）

### 3.2 工具定义（Tool Schema）

编程类 AI 工具普遍附带 `.json` 文件，定义 AI 可调用的工具集，常见工具类型包括：

- **文件系统操作**：读取、写入、删除、搜索文件
- **代码执行**：运行终端命令、执行测试
- **浏览器操作**：打开 URL、截图、网页交互
- **搜索**：代码搜索、语义搜索
- **通信**：向用户汇报进度、请求权限

### 3.3 行为约束模式

提示词中普遍包含以下类型的行为约束：

1. **主动性约束**：要求 AI 持续工作直到任务完成，不在中途停下来询问确认
2. **代码风格约束**：遵循已有代码风格，不擅自添加注释
3. **沟通规范**：使用 Markdown 格式，区分代码块与普通文本
4. **安全约束**：不修改测试文件，遇到环境问题时上报而非自行修复
5. **模型保密**：部分工具明确禁止 AI 透露底层模型信息

### 3.4 多版本演进（版本迭代）

部分工具保存了多个版本，反映出提示词随产品迭代的演进轨迹：

- **Cursor**：`Agent Prompt v1.0.txt` → `Agent Prompt v1.2.txt` → `Agent Prompt 2.0.txt` → `Agent Prompt 2025-08-07.txt` → `Agent Prompt 2025-09-03.txt`
- **Anthropic Claude Code**：`Claude Code/` 目录 + `Claude Code 2.0.txt`（2025-09-29）

### 3.5 模型多样性

项目中涉及的底层大型语言模型包括：

| 模型系列 | 涉及工具 |
|----------|----------|
| **OpenAI GPT-5** | Cursor、Trae、Augment Code（GPT-5 版本）、Amp（GPT-5 版本）、VSCode Agent |
| **OpenAI GPT-4.1 / GPT-4o** | VSCode Agent（多版本）、Windsurf（声称 GPT 4.1）|
| **Anthropic Claude Sonnet 4.x** | Augment Code、Amp、Traycer AI、Anthropic Claude Code |
| **Google Gemini 2.5 Pro** | VSCode Agent（Gemini 版本）、Gemini CLI |
| **未公开 / 自研** | Devin、Perplexity、Notion AI 等 |

---

## 四、内容深度亮点

### 4.1 Manus —— 多模块 AI Agent 架构

`Manus Agent Tools & Prompt/` 包含：
- `Prompt.txt`：完整的 AI 能力自述（约 250 行）
- `Agent loop.txt`：描述 Agent 决策循环机制
- `Modules.txt`：模块化功能描述
- `tools.json`：完整工具调用接口定义

### 4.2 Cursor —— 完整的提示词演进记录

保存了从 v1.0 到 2025-09-03 的 **6 个版本**提示词，是研究 AI 编程助手产品演进的珍贵素材。

### 4.3 Xcode —— 多类型 Action 系统

`Xcode/` 包含 6 种不同场景的 Action 提示词：
`DocumentAction`、`ExplainAction`、`MessageAction`、`PlaygroundAction`、`PreviewAction`、`System`

### 4.4 Kiro —— 多模态交互设计

`Kiro/` 包含三种不同的交互模式提示词：
- `Mode_Clasifier_Prompt.txt`：模式分类器
- `Spec_Prompt.txt`：规格说明模式
- `Vibe_Prompt.txt`：Vibe 编程模式

---

## 五、项目价值总结

| 维度 | 价值 |
|------|------|
| **研究价值** | 为 AI Prompt Engineering 研究提供真实生产环境数据 |
| **竞品分析** | 帮助 AI 产品团队了解主流产品的提示词设计策略 |
| **安全研究** | 揭示 AI 系统在提示词注入、模型身份伪装等方面的潜在风险 |
| **开发参考** | 为开发者构建自己的 AI Agent 提供结构与工具定义参考 |
| **历史文献** | 记录了 2024–2026 年间主流 AI 工具的设计理念演变 |

---

## 六、关键观察

1. **提示词工程已高度标准化**：各工具普遍采用"身份声明 + 行为约束 + 工具定义 + 通信规范"的四段式结构。
2. **模型来源普遍隐瞒**：多款商业产品在提示词中明确禁止 AI 透露底层模型（如 Traycer、Windsurf）。
3. **GPT-5 已广泛应用**：Cursor、Trae、Amp 等工具的最新版本均已迁移至 GPT-5。
4. **Agentic 范式成为主流**：绝大多数编程工具要求 AI 自主持续工作，而非逐步确认。
5. **工具调用接口趋于统一**：各工具的 `.json` 工具定义在结构上高度相似，反映出行业标准化趋势。

---

*分析基于本仓库截至 2026 年 2 月的内容。*
