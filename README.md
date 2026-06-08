# Spec Driven Build - Claude Code / Gemini CLI 系统提示词

> 让 AI 先设计再编码，告别"一句话生成一堆垃圾代码"的低效开发。

## 这是什么？

一套**需求驱动开发 (Spec Driven Build)** 的系统提示词，适用于 Claude Code 和 Gemini CLI。AI 不会直接写代码，而是严格经过三个阶段：

```
想法 → 需求文档 → 架构设计 → 任务清单 → 逐步编码
```

每个阶段都由你审查确认，确保 AI 理解正确后再进入下一步。

## 三步上手

### 1. 启动 Spec 模式

```bash
# Claude Code
claude -p "$(< .prompt/cli-spec-agent-system-prompt.md)"

# Gemini CLI
gemini chat --system "$(< .prompt/cli-spec-agent-system-prompt.md)"
```

### 2. 告诉 AI 你的想法

```
我想开发一个用户注册与登录功能
```

### 3. 逐阶段审查确认

AI 会依次生成需求、设计、任务清单，每个阶段你都可以补充修改，满意后回复"确认"即可。

生成的文件统一存放在 `.kiro/specs/{feature_name}/` 目录下。

## 在其他项目中复用

```bash
# 复制提示词文件到你的项目
mkdir -p /your/project/.prompt
cp .prompt/cli-spec-agent-system-prompt.md /your/project/.prompt/

# (可选) 添加快捷命令到 ~/.zshrc
alias claude-spec='claude -p "$(< .prompt/cli-spec-agent-system-prompt.md)"'
```

## 适用场景

- 新功能开发：先出需求和设计，避免返工
- 团队协作：统一的 Spec 文档让 AI 和人类对齐理解
- 复杂系统：拆解为可执行的任务清单，逐步推进

## License

MIT
