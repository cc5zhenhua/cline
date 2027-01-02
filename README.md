<p align="center">
  <img src="assets/icons/icon.png" width="80" alt="Cline" />
</p>

<h1 align="center">Cline 增强版</h1>

<p align="center">
基于 <a href="https://github.com/cline/cline">Cline</a> 二次开发的 AI 编程助手
</p>

## 项目简介

本项目基于开源 AI 编程助手 [Cline](https://github.com/cline/cline) 进行二次开发，在保留 Cline 全部核心能力（多模型接入、Plan/Act 模式、MCP 扩展等）的基础上，重点优化了界面布局与文件操作体验，让「边聊边改代码」更顺手。

<p align="center">
  <img src="screenshot.png" width="800" alt="Cline 增强版界面预览" />
</p>

<p align="center">
  <img src="screenshot2.png" width="800" alt="Cline 增强版界面预览 2" />
</p>

<p align="center">
  <img src="screenshot3.png" width="800" alt="Cline 增强版界面预览 3" />
</p>

## 相比原版 Cline 的优化

- 📂 **文件树**：内置项目文件树面板，直接浏览、打开项目结构
- 🔍 **文件搜索**：快速搜索项目中的文件
- 🧱 **终端与聊天布局**：终端与聊天面板自由排列，边运行命令边与 AI 对话
- ✏️ **文件编辑**：支持在界面中直接编辑文件，AI 的修改实时可见
- 🗂️ **多工作空间**：支持同时添加和切换多个工作空间，一站式管理多个项目
- ⚡ **多实例运行**：支持同时运行多个实例，多任务并行处理，互不干扰

## 主要功能

- **跨文件代码修改**：自动读取项目结构，理解文件之间的关联，协调修改多处代码
- **Diff 审查与回滚**：每次修改以 diff 形式展示，可审阅、调整或撤销，支持 Checkpoint 回滚
- **终端命令执行**：安装依赖、运行构建、执行测试，实时查看命令输出
- **Plan / Act 双模式**：先规划后执行，关键操作需人工确认，也可开启自动批准
- **项目规则**：通过 `.clinerules` 定义项目规范，AI 自动遵循
- **MCP 扩展**：连接数据库、调用 API、操作外部系统

## 支持的 LLM Provider

不锁定任何单一厂商，按需选择：

| Provider | 说明 |
|----------|------|
| Anthropic | Claude 系列 |
| OpenAI | GPT 系列 |
| Google | Gemini 系列 |
| OpenRouter | 200+ 模型任选 |
| AWS Bedrock | Claude、Llama 等 |
| Cerebras / Groq | 高速推理模型 |
| **Ollama / LM Studio** | **本地模型，离线可用，代码不出本机** |
| 任意 OpenAI 兼容 API | 自建或第三方端点 |

## 适合人群

- 希望在 IDE 中获得可视化、对话式 AI 编程体验的开发者
- 需要使用本地模型（Ollama 等）保障代码隐私的团队与个人
- 经常需要边跑终端命令、边和 AI 讨论并修改代码的工程师
- 想基于 Cline 继续二次开发的开源爱好者

## 使用许可

本软件个人免费使用。
