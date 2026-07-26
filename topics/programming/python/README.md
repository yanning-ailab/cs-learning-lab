# Python

[← Back to Topic Map](../../../README.md)

## 1. Goal

把 Python 作为自动化、数据处理、API 调用与 AI 应用开发的主力语言。目标不是背完语法，而是能独立完成一个可运行、可排错的小工具。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · Environment and Execution</strong></summary>

- Python Interpreter（解释器）
- Python 文件、交互环境与命令行执行
- `pip` 包管理器
- Virtual Environment（虚拟环境）
- Package、Module 与 Library
- `requirements.txt` 与依赖版本

</details>

<details>
<summary><strong>Level 2 · Language Fundamentals</strong></summary>

- Variable、Number、String、Boolean 与 `None`
- List、Tuple、Dictionary 与 Set
- Condition、Loop 与 Comprehension（推导式）
- Function、Parameter、Return
- Scope（作用域）与可变对象

</details>

<details>
<summary><strong>Level 3 · Program Structure</strong></summary>

- Module、Package 与 `import`
- `__name__ == "__main__"`
- Exception（异常）与错误处理
- Class、Object 与基础面向对象
- Type Hints（类型提示）
- Context Manager（上下文管理器）

</details>

<details>
<summary><strong>Level 4 · Files and Data</strong></summary>

- File I/O（文件输入输出）
- `pathlib` 路径处理
- JSON、CSV 与文本数据
- Regular Expression（正则表达式）
- 数据验证与编码
- 日期、时间与日志

</details>

<details>
<summary><strong>Level 5 · API and Automation</strong></summary>

- HTTP Request 与 Response
- 使用 `requests` 或其他客户端调用 API
- Header、Parameter、Body 与 Authentication
- Environment Variables 与 API Key
- CLI（命令行工具）
- 定时任务、批处理与自动化脚本

</details>

<details>
<summary><strong>Level 6 · Engineering Quality</strong></summary>

- 项目目录结构
- Logging（日志）
- Debugging（调试）
- Unit Test（单元测试）
- Formatting、Linting 与 Type Check
- 配置、依赖与错误边界

</details>

<details>
<summary><strong>Level 7 · AI Application Development</strong></summary>

- 调用大模型 API
- Structured Output（结构化输出）
- Tool Calling（工具调用）
- RAG（检索增强生成）
- Agent 与 Workflow
- 简单 Web API 与后台服务

</details>

## 3. Notes

- 虚拟环境用于隔离不同项目的依赖，避免版本互相影响。
- Dictionary 适合使用 Key（键）快速找到 Value（值）。
- API Key 应从环境变量读取，不能直接写进公开代码。

## 4. Questions

- [ ] 为什么必须使用虚拟环境？
- [ ] Module、Package 和 Library 的边界是什么？
- [ ] 同步与异步 Python 分别适合什么场景？

## 5. Mastery Checklist

- [ ] 能安装 Python 并创建虚拟环境
- [ ] 能使用函数与常用数据结构解决基础问题
- [ ] 能读写 JSON、CSV 与普通文本文件
- [ ] 能处理常见异常并输出日志
- [ ] 能调用一个需要身份验证的 API
- [ ] 能把代码整理成清晰的小型项目
- [ ] 能编写并测试一个调用 AI 模型的实用工具
