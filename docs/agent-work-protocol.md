# Agent Thinking and Work Protocol

[中文](#智能体分析与工作协议) · [Code Oracle](../README.md)

Use this protocol for engineering work that needs a traceable result. Scale the detail and verification to the task.

| Stage | Work | Evidence to report |
| --- | --- | --- |
| Define the task | Establish the expected behavior, observed problem, constraints, and acceptance criteria. | A concrete outcome and the condition that would establish success. |
| Gather evidence | Read relevant source, diffs, logs, and tests. Check competing explanations with focused observations. | File paths and line numbers where available, relevant diagnostics, and hypotheses that still need checking. |
| Make the change | Choose the smallest adequate change within the requested scope. For review-only work, record findings and proposed corrections. | Changed behavior or review findings, with the affected callers and data where relevant. |
| Verify and deliver | Rerun the original scenario when feasible and check nearby behavior that might regress. Report gaps explicitly. | Commands or checks actually performed, observed results, and remaining verification. |

## Applying the protocol

- **Debugging** starts with the failing behavior and follows the relevant error to the input or state that caused it.
- **Code review** ranks findings by impact and includes the location, trigger, observable consequence, and focused correction.
- **Fix verification** compares the expected outcome with observed results. Mark the original behavior as **Verified**, **Partly verified**, or **Unverified** according to coverage. Keep proposed checks distinct from checks already performed.

Apply the target project's instructions first. For supported stacks, [Coding Standards Skill](https://github.com/Jorgut/coding-standards-skill) supplies additional implementation and review guidance.

## 智能体分析与工作协议

适用于需要明确验收结果的工程任务。根据任务复杂度决定检查深度和交付篇幅。

1. **明确任务**。记录预期行为、实际问题、约束和验收条件。
2. **收集证据**。查阅代码、差异、日志与测试。给出可定位的文件或诊断信息，并标明待验证的假设。
3. **执行变更**。在授权范围内做足以解决问题的最小修改，说明影响。只做审查时，给出问题位置、触发条件、后果和修正建议。
4. **验证与交付**。条件允许时复测原场景和可能回归的相邻行为。列出实际执行的检查、结果和剩余验证项，并给出「已验证」「部分验证」或「未验证」的结论。

[早期 GPT Thinking Protocol](history/gpt-thinking-protocol.md) 记录了 Code Oracle 的项目沿革。
