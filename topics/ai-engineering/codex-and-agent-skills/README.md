# Codex and Agent Skills

[← Back to Topic Map](../../../README.md)

## 1. Goal

学会使用 Codex 理解、修改和验证真实项目，并将重复流程沉淀为 Agent Skill（智能体技能）。重点是稳定完成任务，而不是只学习提示词技巧。

## 2. Knowledge Map

<details open>
<summary><strong>Part A · Codex Working Model</strong></summary>

- Codex 能做什么、不能做什么
- Workspace（工作区）与项目上下文
- 系统指令、项目规则与用户请求
- 文件读取、搜索、修改与验证
- 权限、沙箱与外部操作边界
- Plan、Execute、Verify（计划、执行、验证）

</details>

<details>
<summary><strong>Part B · Understand a Project</strong></summary>

- 阅读 README 与项目规则
- 分析目录结构
- 定位入口文件
- 识别运行时、依赖与脚本
- 查找调用关系和数据流
- 查看 Git Diff 与既有测试

</details>

<details>
<summary><strong>Part C · Make Changes Safely</strong></summary>

- 明确需求与修改范围
- 先定位原因，再决定是否修改
- 小范围编辑与避免无关重构
- 运行测试、构建或手动验证
- 处理脏工作区与保留用户改动
- Commit、Push 与 Pull Request

</details>

<details>
<summary><strong>Part D · Skill Anatomy</strong></summary>

- Skill 的作用与触发方式
- `SKILL.md`
- Name、Description 与 Instructions
- References、Assets、Scripts 与 Templates
- 输入、输出与完成标准
- Progressive Disclosure（渐进式加载）

</details>

<details>
<summary><strong>Part E · Skill Design</strong></summary>

- 目标任务与适用边界
- 触发条件与禁止条件
- 固定流程与决策点
- 示例、反例与质量标准
- 错误处理与安全要求
- 简单、可复用与低维护成本

</details>

<details>
<summary><strong>Part F · Skills, Tools and MCP</strong></summary>

- Skill 与 Prompt 的区别
- Skill 与 Plugin（插件）的关系
- Tool（工具）调用
- MCP 与外部数据、应用连接
- API、脚本与本地文件
- 何时只需要说明，何时需要可执行工具

</details>

<details>
<summary><strong>Part G · Evaluation and Maintenance</strong></summary>

- 使用真实样例测试
- 检查输出是否稳定、完整、可执行
- 记录失败场景
- 版本更新与向后兼容
- 外部 Skill 的来源、License 与安全审查
- 删除过时规则和重复说明

</details>

<details>
<summary><strong>Part H · Practical Skills</strong></summary>

- 小红书选题 Skill
- 封面方向 Skill
- GitHub 项目解读 Skill
- 学习笔记整理 Skill
- 项目初始化检查 Skill
- 内容生产工作流 Skill

</details>

## 3. Notes

- Skill 是一套可复用的任务说明和资源，不等同于完整软件。
- MCP 负责连接外部工具和数据，Skill 负责规定如何完成任务。
- Codex 的修改必须通过 Diff、测试或实际运行进行验证。

## 4. Questions

- [ ] 什么情况值得创建 Skill，而不是继续使用普通提示词？
- [ ] Skill、Plugin、MCP 和 API 如何组合？
- [ ] 如何测试一个内容类 Skill 的稳定性？

## 5. Mastery Checklist

- [ ] 能让 Codex 清楚解释一个小型项目
- [ ] 能用 Codex 完成小范围修改并检查 Diff
- [ ] 能运行适当的测试或手动验证
- [ ] 能解释 Skill、Tool、Plugin、MCP 与 API 的区别
- [ ] 能创建一个纯指令型 Skill
- [ ] 能为 Skill 添加参考资料、模板或脚本
- [ ] 能使用真实样例评测并迭代 Skill
- [ ] 能识别外部 Skill 的权限与安全风险
