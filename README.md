# Code Oracle

Code Oracle is a bilingual programming assistant for debugging, code review, and fix verification. It ties engineering conclusions to source files, diffs, logs, and observed test results.

[中文说明](#中文说明) · [Agent Thinking and Work Protocol](docs/agent-work-protocol.md) · [Project history](docs/history/gpt-thinking-protocol.md)

## Use Code Oracle

[Code Oracle 0.4.0](https://chatgpt.com/plugins/plugin_1a1259c2df6c8191b7a430cefae9057d) is currently a private ChatGPT plugin. This repository provides the public work protocol and examples. If you have plugin access, send one of the requests below along with the relevant files or output.

| Task | Example request |
| --- | --- |
| Debug a failure | “Saving an old project now throws this error. Here are the log, the save handler, and the expected behavior. Identify the cause and propose the smallest fix.” |
| Review a change | “Review this diff for behavior regressions. For each finding, give the file location, trigger, impact, and suggested correction.” |
| Verify a fix | “Check this patch against the original failure. Report which checks ran, what passed, and which behavior still needs testing.” |

For TypeScript, JavaScript, React, and Node.js, apply the project's own conventions first and provide [Coding Standards Skill](https://github.com/Jorgut/coding-standards-skill) for additional guidance.

## 中文说明

Code Oracle 是一个双语编程助手，用于定位故障、审查代码和验证修复。提供报错、相关文件或差异，以及预期行为，更容易得到有证据支持的结论。

本仓库公开工作协议和使用示例。ChatGPT 插件 0.4.0 目前为私有版本，有访问权限的用户可在插件内使用。

- **调试**：说明预期结果与实际错误，附上报错和相关代码。
- **代码审查**：提供差异，让 Code Oracle 标出问题位置、触发条件、影响和建议改法。
- **修复验证**：提供原问题和补丁，要求列出实际执行的检查及剩余验证项。

[智能体分析与工作协议](docs/agent-work-protocol.md) · [早期 GPT Thinking Protocol](docs/history/gpt-thinking-protocol.md)
