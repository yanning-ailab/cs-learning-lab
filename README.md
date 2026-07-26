# CS Learning Lab

> 面向 AI 应用与计算机科学的个人框架性学习库。

这个仓库用于建立一张清晰、可扩展的知识地图。它不追求一次收集所有资料，而强调：

> **问题驱动 → 建立框架 → 实际操作 → 输出结果 → 持续沉淀**

## Current Focus

当前只深入以下 5 个主题，其余主题先保留知识框架，避免同时进入过多领域：

- [ ] [Git and GitHub](topics/foundations/git-and-github/)
- [ ] [Codex and Agent Skills](topics/ai-engineering/codex-and-agent-skills/)
- [ ] [Python](topics/programming/python/)
- [ ] [AI and LLM Foundations](topics/ai-engineering/ai-and-llm-foundations/)
- [ ] [Project Engineering](topics/foundations/project-engineering/)

## Topic Map

### Foundations

| Topic | 学习目标 |
|---|---|
| [Git and GitHub](topics/foundations/git-and-github/) | 管理版本、仓库与协作流程 |
| [Computer Networks](topics/foundations/computer-networks/) | 理解网络、HTTP、DNS 与连接问题 |
| [Operating Systems](topics/foundations/operating-systems/) | 理解程序运行、进程、路径、权限与环境 |
| [Web and API Foundations](topics/foundations/web-and-api-foundations/) | 理解网页、前后端、API 与数据流 |
| [Project Engineering](topics/foundations/project-engineering/) | 看懂、运行、修改、测试和交付项目 |

### Programming

| Topic | 学习目标 |
|---|---|
| [Python](topics/programming/python/) | 自动化、数据处理与 AI 应用开发 |
| [Java](topics/programming/java/) | 理解 Java 工程与面向对象开发 |
| [Data Structures and Algorithms](topics/programming/data-structures-and-algorithms/) | 建立数据组织与问题求解基础 |

### AI Engineering

| Topic | 学习目标 |
|---|---|
| [AI and LLM Foundations](topics/ai-engineering/ai-and-llm-foundations/) | 理解大模型及 AI 应用的基础结构 |
| [Codex and Agent Skills](topics/ai-engineering/codex-and-agent-skills/) | 用 Codex 完成项目并沉淀可复用工作流 |
| [Agents and Coze](topics/ai-engineering/agents-and-coze/) | 构建、测试和发布能执行真实任务的 Agent |

## Quick Access

- [Learning Log](learning-log.md)：问题、未来学习与产品想法
- [Software Setup](software-setup.md)：软件、环境与非敏感登录配置

## Learning Method

```text
遇到问题
→ 找到所属 Topic
→ 确认它位于知识地图的哪一层
→ 学习解决当前问题所需的最小知识
→ 完成一次真实操作或项目结果
→ 用自己的语言写入 Notes
→ 更新 Questions 与 Mastery Checklist
```

## Repository Rules

1. 同一时间只深入少数 Topic。
2. 一个知识点先写进对应 Topic 的 `README.md`。
3. 内容超过约 500—800 字，或需要多个代码示例时，再拆成独立文件。
4. 暂时无法归类的内容统一写入 `learning-log.md`。
5. 不为追求目录完整而创建空文件。
6. 学会一个概念，至少完成一次真实操作或解释。
7. 完整项目成熟后建立独立仓库，本仓库只保留知识和索引。
8. 不提交密码、Token（令牌）、API Key（接口密钥）或个人隐私。

## Repository Progress

- [x] 创建学习仓库
- [x] 建立 Topic 分类与体系化知识框架
- [x] 建立软件配置与安全记录方式
- [ ] 完成第一次本地 Clone（克隆）
- [ ] 完成第一次本地修改、Commit（提交）与 Push（推送）
- [ ] 运行并理解第一个开源项目
- [ ] 创建第一个 Agent Skill（智能体技能）
- [ ] 完成第一个可调用 API 的 Python 小工具

## Security

这是公开仓库。以下内容不得写入任何 Markdown、代码或提交历史：

- 密码、短信验证码、恢复码
- API Key、Access Token、Cookie
- `.env` 中的真实配置
- 身份证件、支付信息、私人地址
- 未公开的伴侣、医疗和财务资料

仓库中只记录密码管理器的**条目名称**，不记录密码本身。
