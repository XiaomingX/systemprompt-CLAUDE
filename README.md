# Spec Driven Build - 快速入门与使用指南

本指南将向您介绍如何在当前项目或任何其他项目中，使用 `gemini cli` 或 `claude code` 配合 Kiro 的工作流，进行**需求驱动开发 (Spec Driven Build)**。

## 什么是 Spec Driven Build？

Spec Driven Build 是一种系统化、渐进式的 AI 辅助开发模式。在这个模式下，大模型不会一开始就直接写代码，而是遵循以下三个严格的阶段：

1. **Requirements (需求梳理)**: 根据您的一句话想法，产出标准的 EARS (Easy Approach to Requirements Syntax) 格式用户故事和验收标准。
2. **Design (架构设计)**: 基于确认的需求，进行相关技术栈调研，并产出详细的架构、数据模型、API和异常处理设计。
3. **Tasks (任务列表)**: 基于设计文档，产出详细的、可由大模型逐步执行的编码任务清单 (Task list)。

所有生成的文件会统一存放于 `.kiro/specs/{feature_name}/` 目录下。

---

## 当前项目的快速开始

在当前项目中，我已经为您配置好了以下内容：
- `.kiro/specs/`: 用于存放 Spec 产出物的标准目录。
- `.prompt/cli-spec-agent-system-prompt.md`: 适配了纯 CLI 环境 (去除了特定 UI 工具限制) 的系统提示词。

### 使用 Claude Code
在终端中运行以下命令启动 Claude Code 并注入 Spec 模式的 System Prompt：

```bash
claude -p "$(< .prompt/cli-spec-agent-system-prompt.md)"
```
*启动后，在对话中直接输入你的想法，例如：`我想开发一个用户注册与登录功能`。*

### 使用 Gemini CLI
根据您使用的 gemini cli 的具体版本与命令结构，通常可以通过 `--system` 或类似参数加载提示词。若您的 CLI 工具支持读取文件：

```bash
gemini chat --system "$(< .prompt/cli-spec-agent-system-prompt.md)"
```
*(请根据您本地实际安装的 Gemini CLI 工具的参数名称调整，例如 `gemini --system-instruction ...`)*

### 交互流程

1. **输入想法**: 你告诉 AI 想要做什么。
2. **审查 Requirements**: AI 会在 `.kiro/specs/` 下创建需求文档并询问你是否满意。如果你觉得缺少了什么，直接回复补充。满意则回复“确认/通过/looks good”。
3. **审查 Design**: AI 继续生成设计文档并询问。你可以让 AI 补充具体的库或框架选型。确认后回复“通过”。
4. **审查 Tasks**: AI 生成代码任务清单并询问。确认后，Spec 生成阶段完成。
5. **开始编码**: 此时您可以另开一个普通的 Agent 会话（或继续），让它读取 `.kiro/specs/{feature_name}/tasks.md`，然后指示：“请按照任务列表，执行第一步任务”。

---

## 如何在其他项目中快速复用？

如果您想在其他项目中也启用这套流程，只需执行以下简单的 2 步：

### 第一步：复制必要文件
将当前项目中的提示词文件和目录结构拷贝到您的新项目中：

```bash
# 假设您的新项目路径为 /path/to/new_project
mkdir -p /path/to/new_project/.prompt
mkdir -p /path/to/new_project/.kiro/specs

# 拷贝 System Prompt
cp .prompt/cli-spec-agent-system-prompt.md /path/to/new_project/.prompt/
```

### 第二步：配置快捷命令 (可选推荐)
为了避免每次都输入长串的启动命令，您可以将以下 alias 添加到您的 `~/.zshrc` 或 `~/.bashrc` 中：

```bash
alias claude-spec='claude -p "$(< .prompt/cli-spec-agent-system-prompt.md)"'
alias gemini-spec='gemini chat --system "$(< .prompt/cli-spec-agent-system-prompt.md)"'
```

保存并 `source ~/.zshrc` 后，在任何配有该 `.prompt` 文件的项目中，只需在终端输入 `claude-spec` 或 `gemini-spec` 即可快速开启 Spec Driven 模式进行架构设计！
