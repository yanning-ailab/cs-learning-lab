# Project Engineering

[← Back to Topic Map](../../../README.md)

## 1. Goal

掌握一个项目从“看不懂”到“能运行、能修改、能验证、能交付”的完整流程。这里关注工程实践，不追求复杂架构。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · Read a Project</strong></summary>

- README 与项目目标
- Entry Point（入口文件）
- Source Code（源代码）、Config（配置）与 Assets（资源）
- Dependency（依赖）与 Scripts（脚本）
- 前端、后端、数据库和共享模块

</details>

<details>
<summary><strong>Level 2 · Prepare the Environment</strong></summary>

- Runtime（运行时）与版本
- Package Manager（包管理器）
- 安装依赖
- Environment Variables 与 `.env`
- 本地配置、密钥与权限

</details>

<details>
<summary><strong>Level 3 · Run and Debug</strong></summary>

- Install、Run、Build、Test
- Dev Server（开发服务器）
- Log、Stack Trace（错误堆栈）与错误定位
- Debugger（调试器）
- Stop、Restart 与清理缓存

</details>

<details>
<summary><strong>Level 4 · Change Safely</strong></summary>

- 先理解后修改
- 小范围改动与 Diff（差异）检查
- Git Branch 与 Commit
- Error Handling（错误处理）
- Unit Test、Integration Test 与手动验证

</details>

<details>
<summary><strong>Level 5 · Quality</strong></summary>

- Formatting（格式化）与 Linting（静态检查）
- Type Check（类型检查）
- Logging 与可观察性
- Dependency Security（依赖安全）
- 性能与可维护性基础

</details>

<details>
<summary><strong>Level 6 · Deliver and Maintain</strong></summary>

- Build Artifact（构建产物）
- Deployment、Hosting 与 Domain
- CI/CD（持续集成与持续部署）基础
- Documentation、Installation Guide 与 Changelog
- Backup、Rollback（回滚）与版本维护

</details>

## 3. Notes

- 阅读项目时先找 README、依赖文件、脚本和入口文件。
- 环境问题、依赖问题和代码问题需要分开判断。
- 修改后必须查看 Diff，并用实际运行或测试验证结果。

## 4. Questions

- [ ] 如何快速判断一个陌生项目使用了哪些技术？
- [ ] Build 与 Run 的区别是什么？
- [ ] 什么时候需要单元测试，什么时候手动验证足够？

## 5. Mastery Checklist

- [ ] 能看懂普通项目的目录与 README
- [ ] 能识别运行时、包管理器、依赖和环境变量
- [ ] 能按说明在本地运行一个开源项目
- [ ] 能读取日志并定位基础错误
- [ ] 能让 Codex 修改一个小功能并检查 Diff
- [ ] 能运行相关测试或完成手动验证
- [ ] 能完成基础部署并写清安装说明
