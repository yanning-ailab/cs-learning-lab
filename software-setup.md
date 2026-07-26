# Software Setup

> 记录已经安装的软件、开发环境、关键配置和恢复方式。

本页用于帮助未来重装电脑、迁移环境和排查配置问题。它不是密码库。

## Security Rules

### 可以记录

- 软件名称、版本、用途
- 官方下载地址和安装方式
- 安装路径
- 非敏感配置
- 登录账号的公开用户名
- 登录方式，例如 GitHub OAuth（网页授权）
- 密码管理器中的条目名称
- 配置文件的备份位置

### 禁止记录

- 真实密码
- API Key、Access Token、Cookie
- 短信验证码和恢复码
- 私人邮箱、手机号和支付信息
- `.env` 文件中的真实值

即使仓库以后改为私有，也不要把密码提交进 Git 历史。

## Environment Snapshot

| Item | Value |
|---|---|
| Operating System | Windows |
| Architecture | 待填写：x64 / ARM64 |
| Default Shell | PowerShell |
| GitHub Account | `yanning-ailab` |
| Git Protocol | HTTPS |
| Password Storage | Windows Credential Manager / 密码管理器 |

## Development Tools

### Git

- Category: Version Control
- Purpose: 本地版本控制
- Version: 待填写
- Official Website: https://git-scm.com/
- Installation Method: 待填写
- Installation Path: 待填写
- Login Required: No
- Important Configuration:
  - `user.name`: 待填写
  - `user.email`: 待填写
- Status: Installed
- Notes:

### GitHub CLI

- Category: Repository Management
- Purpose: 管理 GitHub 仓库、认证、提交和推送
- Version: 待填写
- Official Website: https://cli.github.com/
- Installation Method: Windows MSI
- Installation Path: `C:\Program Files\GitHub CLI`
- Login Account: `yanning-ailab`
- Login Method: GitHub browser authorization
- Password Manager Entry: `GitHub / yanning-ailab`
- Important Configuration:
  - Git protocol: HTTPS
  - Credential storage: Windows Credential Manager
- Status: Installed
- Notes:

### Codex

- Category: AI Development Tool
- Purpose: 阅读、修改、测试和管理本地项目
- Version: 待填写
- Official Website: 待填写
- Installation Method: 待填写
- Login Method: OpenAI account
- Password Manager Entry: 待填写条目名称
- Important Configuration:
  - Workspace:
  - Skills:
  - Plugins:
- Status: Installed
- Notes:

### Visual Studio Code

- Category: Code Editor
- Purpose: 代码阅读、编辑与调试
- Version: 待填写
- Official Website: https://code.visualstudio.com/
- Installation Method: 待填写
- Installation Path: 待填写
- Login Method: 待填写
- Password Manager Entry: 待填写条目名称
- Important Extensions:
- Status: 待填写
- Notes:

### Python

- Category: Programming Runtime
- Purpose: 自动化、数据处理与 AI 应用
- Version: 待填写
- Official Website: https://www.python.org/
- Installation Method: 待填写
- Installation Path: 待填写
- Package Manager: `pip`
- Environment Tool: 待填写
- Status: 待填写
- Notes:

### Node.js

- Category: JavaScript Runtime
- Purpose: Web、自动化、Skills 和工具开发
- Version: 待填写
- Official Website: https://nodejs.org/
- Installation Method: 待填写
- Installation Path: 待填写
- Package Manager: `npm`
- Status: 待填写
- Notes:

## AI and Productivity Tools

使用以下模板逐项添加：

```markdown
### Software Name

- Category:
- Purpose:
- Version:
- Official Website:
- Installation Method:
- Installation Path:
- Login Account: 仅填写公开用户名或脱敏标识
- Login Method:
- Password Manager Entry: 只写密码管理器条目名称
- Important Configuration:
- Backup or Export:
- Status:
- Notes:
```

建议后续记录：

- ChatGPT
- Notion
- Coze
- Dify
- 图像生成工具
- 剪辑与图片处理软件

## Reinstallation Checklist

- [ ] 确认操作系统和处理器架构
- [ ] 只从官方网站或可信包管理器下载
- [ ] 安装 Git 与 GitHub CLI
- [ ] 恢复 Git 用户名与邮箱
- [ ] 登录 GitHub 并验证 `gh auth status`
- [ ] 安装编辑器与必要扩展
- [ ] 安装项目真正需要的运行时
- [ ] 从密码管理器恢复登录，不复制密码到仓库
- [ ] 验证常用项目能够运行
