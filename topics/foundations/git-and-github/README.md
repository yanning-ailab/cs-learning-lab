# Git and GitHub

[← Back to Topic Map](../../../README.md)

## 1. Goal

理解 Git（版本控制工具）与 GitHub（代码托管与协作平台）的分工，能够独立管理学习仓库、阅读开源项目并完成基础协作。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · Core Mental Model</strong></summary>

- Git 与 GitHub 的区别
- Local Repository（本地仓库）与 Remote Repository（远程仓库）
- Working Directory（工作区）、Staging Area（暂存区）、Commit History（提交历史）
- Repository、File、Folder 与 Default Branch（默认分支）

</details>

<details>
<summary><strong>Level 2 · Daily Workflow</strong></summary>

- `git init`、`git clone`、`git status`
- `git add`、`git commit`
- `git push`、`git pull`、`git fetch`
- Commit Message（提交说明）的基本写法
- 使用 `.gitignore` 排除不应提交的文件

</details>

<details>
<summary><strong>Level 3 · Branching and Collaboration</strong></summary>

- Branch（分支）的用途
- Merge（合并）与 Merge Conflict（合并冲突）
- Fork（派生副本）与 Clone（克隆）的区别
- Pull Request（拉取请求）
- Code Review（代码审查）

</details>

<details>
<summary><strong>Level 4 · Repository Management</strong></summary>

- README、License、CONTRIBUTING、CHANGELOG
- Issues、Labels、Milestones
- GitHub Projects、Discussions、Releases
- 判断项目活跃度、维护质量与使用风险

</details>

<details>
<summary><strong>Level 5 · Security and Automation</strong></summary>

- Secret（密钥）与环境变量
- 敏感信息泄露后的处理
- GitHub Actions 基础
- Dependabot 与依赖更新
- 仓库权限与公开范围

</details>

## 3. Notes

> 新笔记先写在这里；内容变长后再拆成独立 `.md` 文件并添加链接。

- Repository：保存项目文件与版本历史的空间。
- Commit：一次有明确说明、可以回溯的版本记录，不等同于普通“保存”。
- GitHub Project 用于管理进度，知识正文应保存在仓库文件中。

## 4. Questions

- [ ] 本地修改如何安全同步到远程仓库？
- [ ] 什么情况下需要新建 Branch？
- [ ] Fork、Clone 和 Template Repository 分别适合什么场景？

## 5. Mastery Checklist

- [ ] 能解释 Git、GitHub、本地仓库和远程仓库的关系
- [ ] 能独立 Clone、修改、Commit、Pull 与 Push
- [ ] 能建立 Branch 并发起 Pull Request
- [ ] 能处理一次简单的合并冲突
- [ ] 能阅读 README、License、Issues 和 Releases
- [ ] 能使用 Issue 与 GitHub Project 管理任务
- [ ] 知道如何避免提交 API Key 和隐私信息
