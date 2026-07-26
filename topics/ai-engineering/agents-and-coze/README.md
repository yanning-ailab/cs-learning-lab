# Agents and Coze

[← Back to Topic Map](../../../README.md)

## 1. Goal

先理解 Agent（智能体）的通用结构，再使用 Coze 等平台构建能够完成真实任务的智能体。目标不是堆砌节点，而是实现清晰、可靠、可测试的工作流。

> 平台界面和功能名称可能持续更新，本页优先沉淀不会轻易过时的通用概念。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · Agent Fundamentals</strong></summary>

- Agent 与普通聊天机器人的区别
- Model、Prompt、Input 与 Output
- Goal（目标）、Constraint（约束）与 Success Criteria（成功标准）
- Single-turn 与 Multi-turn Conversation
- Workflow 与自主 Agent

</details>

<details>
<summary><strong>Level 2 · Instructions</strong></summary>

- Role（角色）与任务目标
- Context（上下文）
- Input / Output Contract（输入输出约定）
- Step-by-step Workflow
- Example 与 Counterexample（反例）
- Error Handling 与边界

</details>

<details>
<summary><strong>Level 3 · Knowledge</strong></summary>

- Knowledge Base（知识库）
- Document、Chunk 与 Metadata
- Retrieval 与 Reranking
- Citation 与来源可追溯
- 知识更新、删除和权限
- RAG 的效果判断

</details>

<details>
<summary><strong>Level 4 · Tools and Plugins</strong></summary>

- Tool 与 Plugin
- API 与参数
- Authentication（身份验证）
- 输入校验与错误响应
- 外部数据读写
- 最小权限原则

</details>

<details>
<summary><strong>Level 5 · Workflow Design</strong></summary>

- Start、Input 与 Output Node
- LLM Node（模型节点）
- Condition（条件）与 Branch（分支）
- Variable（变量）
- Loop（循环）
- Code Node 与 Tool Node
- 超时、重试与失败回退

</details>

<details>
<summary><strong>Level 6 · State and Memory</strong></summary>

- Conversation Context
- Session（会话）
- User Profile（用户档案）
- Short-term 与 Long-term Memory
- Variable、Database 与 External Storage
- 数据生命周期与隐私

</details>

<details>
<summary><strong>Level 7 · Testing and Evaluation</strong></summary>

- Normal Case、Edge Case 与 Failure Case
- Prompt、知识检索与工具调用分别测试
- Accuracy、Completion 与 User Experience
- 日志和失败原因分析
- 成本、延迟和调用次数
- 人工审核与风险控制

</details>

<details>
<summary><strong>Level 8 · Publish and Integrate</strong></summary>

- Version（版本）与发布
- Channel（渠道）
- API Access
- Web、App 与第三方平台接入
- 权限、限流与配额
- 监控、更新和回滚

</details>

<details>
<summary><strong>Level 9 · Practical Agents</strong></summary>

- 内容选题 Agent
- 知识库问答 Agent
- 每日规划 Agent
- 客服与信息收集 Agent
- 自媒体工作流 Agent
- 多工具协作 Agent

</details>

## 3. Notes

- Agent 的价值来自完成任务，而不是角色设定有多复杂。
- Workflow 适合流程明确的任务；自主 Agent 适合需要动态决策的任务。
- 知识库、工具和记忆应该根据真实需求逐步增加。

## 4. Questions

- [ ] 什么任务适合 Agent，什么任务使用固定 Workflow 更好？
- [ ] Agent 的长期记忆应保存哪些内容？
- [ ] 如何为工具调用设计权限和失败回退？

## 5. Mastery Checklist

- [ ] 能解释 Agent、Workflow、Prompt 与 Tool 的区别
- [ ] 能写出目标清晰、边界明确的 Agent 指令
- [ ] 能连接并测试知识库
- [ ] 能配置一个带身份验证的工具或 API
- [ ] 能设计包含条件与错误处理的基础 Workflow
- [ ] 能区分会话上下文、用户档案和长期记忆
- [ ] 能使用正常与失败案例评测 Agent
- [ ] 能发布并通过至少一个渠道实际调用
