# AI and LLM Foundations

[← Back to Topic Map](../../../README.md)

## 1. Goal

建立足以支撑 AI 应用开发的大模型知识框架。前期重点是理解系统结构、能力边界和产品决策，不要求先掌握完整数学推导。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · AI Landscape</strong></summary>

- AI（人工智能）
- Machine Learning（机器学习）
- Deep Learning（深度学习）
- Generative AI（生成式人工智能）
- LLM（大语言模型）
- Model、Application 与 Product 的区别

</details>

<details>
<summary><strong>Level 2 · Model Fundamentals</strong></summary>

- Neural Network（神经网络）
- Transformer
- Attention（注意力机制）
- Token 与 Tokenization（分词）
- Parameter（参数）
- Context Window（上下文窗口）
- Training（训练）与 Inference（推理）

</details>

<details>
<summary><strong>Level 3 · How Models Generate</strong></summary>

- Next-token Prediction（下一词元预测）
- Probability（概率）
- Temperature 与 Sampling（采样）
- System Prompt、User Prompt 与 Context
- Reasoning（推理）与回答生成
- Hallucination（幻觉）
- 模型能力与知识时效性

</details>

<details>
<summary><strong>Level 4 · Application Interfaces</strong></summary>

- Prompt Engineering（提示词工程）
- API 调用
- Structured Output（结构化输出）
- Function Calling 与 Tool Calling
- Multimodal Input（多模态输入）
- Streaming、Cost 与 Latency

</details>

<details>
<summary><strong>Level 5 · Knowledge Enhancement</strong></summary>

- Embedding（向量表示）
- Vector Database（向量数据库）
- Retrieval（检索）
- RAG（检索增强生成）
- Chunking（分块）
- Reranking（重排序）
- Citation（引用）与知识更新

</details>

<details>
<summary><strong>Level 6 · Agent Systems</strong></summary>

- Workflow 与 Agent
- Tool、Memory、State 与 Planning
- Reflection（反思）与 Evaluation（评测）
- MCP（模型上下文协议）
- Single-agent 与 Multi-agent
- Human in the Loop（人工介入）

</details>

<details>
<summary><strong>Level 7 · Model Adaptation</strong></summary>

- Pretraining（预训练）
- Fine-tuning（微调）
- SFT（监督微调）
- RLHF（人类反馈强化学习）
- Distillation（蒸馏）
- Quantization（量化）
- 何时使用 Prompt、RAG 或 Fine-tuning

</details>

<details>
<summary><strong>Level 8 · Evaluation and Safety</strong></summary>

- Accuracy、Reliability 与 Task Success
- 测试集与失败案例
- Prompt Injection（提示词注入）
- Privacy、Data Security 与权限边界
- Cost、Latency 与质量权衡
- 人工审核、日志与可追溯性

</details>

## 3. Notes

- 模型是生成能力的核心，应用把模型、数据、工具和界面组合成解决方案。
- RAG 主要补充外部知识，Tool Calling 让模型执行外部操作。
- 大模型输出具有概率性，关键任务必须评测并保留人工复核。

## 4. Questions

- [ ] Context Window 与长期记忆有什么区别？
- [ ] RAG、Fine-tuning 和 Prompt 分别解决什么问题？
- [ ] Workflow 与 Agent 的判断边界是什么？

## 5. Mastery Checklist

- [ ] 能解释 AI、机器学习、深度学习与大模型的关系
- [ ] 能解释 Token、Context、Parameter 与 Inference
- [ ] 能理解模型为什么会产生幻觉
- [ ] 能使用 API 获得结构化输出
- [ ] 能区分 Prompt、RAG、Tool Calling 与 Fine-tuning
- [ ] 能画出一个基础 AI 应用架构
- [ ] 能设计基本评测并考虑成本、隐私与安全
