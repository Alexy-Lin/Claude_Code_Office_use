# Claude Code 办公使用指南
> 写给不懂编程、但需要用 AI 提升工作效率的职场人

---

## 目录

**入门篇**
1. [Claude Code 是什么？](#1-claude-code-是什么)
2. [安装与配置（接入 DeepSeek API）](#2-安装与配置接入-deepseek-api)
3. [第一次启动：基本操作](#3-第一次启动基本操作)

**使用篇**
4. [CLI 命令速查](#4-cli-命令速查)
5. [对话技巧：怎么说，Claude 才听得懂](#5-对话技巧怎么说claude-才听得懂)

**场景篇**
6. [文档与文件处理](#6-文档与文件处理)
7. [信息整理与研究](#7-信息整理与研究)
8. [自动化重复任务](#8-自动化重复任务)

**进阶篇**
9. [Skill 技能包：一键切换专家模式](#9-skill-技能包一键切换专家模式)
10. [Subagents：派专员处理复杂任务](#10-subagents派专员处理复杂任务)
11. [Hooks：事件自动触发](#11-hooks事件自动触发)
12. [MCP：接入外部系统](#12-mcp接入外部系统)
13. [定时任务：让 AI 在后台自动工作](#13-定时任务让-ai-在后台自动工作)
14. [Slack 集成](#14-slack-集成)
15. [Chrome 扩展：操作网页](#15-chrome-扩展操作网页)

**参考篇**
16. [最佳实践](#16-最佳实践)
17. [常见问题](#17-常见问题)
18. [资源链接](#18-资源链接)

---

## 1. Claude Code 是什么？

Claude Code 是一个可以**直接操作你电脑文件**的 AI 助手。你用中文说清楚要做什么，它来执行——批量处理文件、整理数据、搜索信息、发通知、定时自动运行。

和网页版 Claude 聊天的区别：

| 网页版 Claude | Claude Code |
|--------------|-------------|
| 只能给建议 | 直接操作文件和系统 |
| 每次对话独立 | 保留项目上下文，可跨对话继续 |
| 你来手动执行 | 自动执行，你来审批 |
| 不能定时触发 | 可设置定时任务，关机也能运行 |

**适合用的人：**每天处理大量文档报告、需要定期整理数据、想把重复工作自动化——但不会写代码的职场人。

---

## 2. 安装与配置（接入 DeepSeek API）

Claude Code 本身免费，但需要一个 AI 接口（API）才能运行。本节介绍如何使用 **DeepSeek API**——费用更低、在国内访问更稳定。

### 第一步：安装 Node.js

Node.js 是运行 Claude Code 的基础环境，相当于给软件装一个运行框架。

1. 访问 [nodejs.org](https://nodejs.org)，下载 **LTS 版本**（长期支持版）
2. 按提示安装，全部保持默认选项
3. 安装完成后，打开 **PowerShell**（Windows 键 → 搜索"PowerShell"），输入以下命令确认安装成功：

```powershell
node --version
```

显示版本号（如 `v20.x.x`）即为成功。

> **Mac 用户**：打开"终端"，执行同样命令。如未安装，可通过 Homebrew 执行 `brew install node` 安装。

### 第二步：安装 Claude Code

在 PowerShell 中执行：

```powershell
npm install -g @anthropic-ai/claude-code
```

安装完成后验证：

```powershell
claude --version
```

显示版本号即成功。

### 第三步：获取 DeepSeek API Key

1. 访问 [platform.deepseek.com](https://platform.deepseek.com)，注册账号
2. 进入控制台 → **API Keys** → 点击「创建 API Key」
3. 复制生成的 Key（格式类似 `sk-xxxxxxxxxxxxxxxx`），妥善保存，只显示一次

> DeepSeek 新用户有免费额度，日常办公使用费用极低。

### 第四步：配置 DeepSeek API 接入

配置方式有两种，**推荐方式一**（写配置文件），一次配置永久生效。

---

#### 方式一：写配置文件（推荐，永久生效）

用文本编辑器（记事本）打开或新建以下文件：

- **Windows**：`C:\Users\你的用户名\.claude\settings.json`
- **Mac / Linux**：`~/.claude/settings.json`

将以下内容粘贴进去，把 `<Your DeepSeek API Key>` 替换为你的实际 Key：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "<Your DeepSeek API Key>",
    "ANTHROPIC_MODEL": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-v4-flash",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "CLAUDE_CODE_EFFORT_LEVEL": "max"
  }
}
```

保存后，每次启动 Claude Code 自动生效，无需重复设置。

> 如果 `.claude` 文件夹不存在，手动新建即可。

---

#### 方式二：设置环境变量（临时或系统级）

每次打开终端后执行，本次窗口有效：

**Windows（PowerShell）**：

```powershell
$env:ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN="<Your DeepSeek API Key>"
$env:ANTHROPIC_MODEL="deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-v4-flash"
$env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC="1"
$env:CLAUDE_CODE_EFFORT_LEVEL="max"
```

**Mac / Linux（终端）**：

```bash
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=<Your DeepSeek API Key>
export ANTHROPIC_MODEL=deepseek-v4-pro
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
export CLAUDE_CODE_EFFORT_LEVEL=max
```

要让环境变量永久生效：Windows 搜索「编辑系统环境变量」添加；Mac/Linux 将上述命令追加到 `~/.zshrc`，执行 `source ~/.zshrc` 使其立即生效。

### 第五步：启动

进入你要处理的工作文件夹，启动 Claude Code：

```powershell
cd C:\Users\你的用户名\Documents\工作文件夹
claude
```

看到交互界面即安装成功，可以开始使用。

---

## 3. 第一次启动：基本操作

### 启动方式

```powershell
claude          # 打开交互对话界面（推荐新手）
claude -c       # 继续上次未完成的对话
```

进入界面后，直接用中文说你要做什么。

### 怎么引用文件

用 `@` 符号指向文件或文件夹：

```
@月度报告.docx 帮我提炼关键数据做成摘要

@会议记录/ 把本月的会议记录整理成行动清单
```

### 基本工作流程

```
你输入任务
    ↓
Claude Code 展示执行计划
    ↓
你确认（或修改）
    ↓
Claude Code 自动执行
    ↓
你审查结果
```

> **关键原则**：涉及文件修改的操作，Claude Code 都会先展示计划再请你确认。按 `Esc` 可随时停止。

---

## 4. CLI 命令速查

### 启动命令

| 命令 | 说明 |
|------|------|
| `claude` | 打开交互对话界面 |
| `claude "任务描述"` | 直接执行单个任务后退出 |
| `claude -p "任务"` | 非交互模式，适合脚本调用 |
| `claude -c` | 继续上次对话 |
| `claude --resume "名称"` | 恢复指定名称的历史会话 |

### 常用启动参数

| 参数 | 说明 | 使用场景 |
|------|------|----------|
| `--name "名称"` | 给本次会话命名 | 方便后续恢复 |
| `--bg` | 后台运行，不占用终端 | 处理大量文件时 |
| `--permission-mode auto` | 跳过所有确认提示 | 批处理任务 |
| `--effort high` | 提升推理深度 | 复杂分析任务 |
| `--verbose` | 显示详细执行过程 | 排查问题时 |

**示例**：后台批量处理，完成后继续其他工作

```powershell
claude --bg --name "翻译任务" -p "把 reports/ 下所有英文 DOCX 翻译成中文，保存为同名_CN.docx"

# 查看进度
claude agents
claude attach <任务ID>
```

### 会话管理

| 命令 | 说明 |
|------|------|
| `claude update` | 更新版本 |
| `claude agents` | 列出后台任务 |
| `claude stop <ID>` | 停止后台任务 |
| `claude logs <ID>` | 查看任务日志 |

### 对话中的斜杠命令

在交互界面输入 `/` 开头的命令控制当前会话：

| 场景 | 命令 | 说明 |
|------|------|------|
| **基础** | `/help` | 显示所有命令 |
| | `/clear` | 清空对话，重新开始 |
| | `/exit` | 退出 |
| | `/status` | 查看配额用量 |
| **上下文** | `/compact` | 压缩历史，释放空间（长时间工作后用） |
| | `/memory` | 存储跨对话记忆（个人偏好、常用模板） |
| | `/export` | 导出当前对话 |
| | `/rewind` | 撤销上一步 |
| **任务** | `/plan` | 先制定计划，确认后再执行 |
| | `/tasks` | 查看任务列表 |
| | `/schedule` | 创建定时任务 |
| **工具** | `/skills` | 列出可用 Skill 技能包 |
| | `/model` | 切换 AI 模型 |
| | `/init` | 在当前文件夹创建 CLAUDE.md 说明文件 |

---

## 5. 对话技巧：怎么说，Claude 才听得懂

### 说清楚输入、处理方式、期望输出

| ❌ 太模糊 | ✅ 说清楚 |
|-----------|-----------|
| 帮我整理一下文件 | 把这个文件夹里所有 2024 年的报告，按月份重命名，移动到对应月份子文件夹 |
| 分析一下数据 | 读取销售数据.xlsx，找出销售额最高的前 10 个产品及其环比增长率 |
| 写封邮件 | 写一封给客户李总的跟进邮件，提醒上周会议确定的合同续签，语气正式但友好 |

### 分步骤执行，给验证标准

```
帮我处理这份客户数据，分三步：
第一步：清除重复记录
第二步：补全缺失邮箱（格式：姓名@公司域名）
第三步：按公司规模从大到小排序

每步完成后告诉我处理了多少条，让我确认再继续
```

### 给示例或参考

```
帮我写一份产品发布公告，参考这种风格：
[粘贴示例文字]

要求：专业但不死板，300 字以内，包含产品特点、上线时间、联系方式
```

### 不满意直接追问

```
第二段太生硬，改口语化一点
最后加个行动号召
整体缩短 30%，保留核心信息
```

---

## 6. 文档与文件处理

### 批量提取合同信息

```
@合同文件夹/ 
读取所有 PDF 和 Word 文件，提取每份合同的甲方公司名称、金额、到期日，
整理成表格，保存为"合同汇总.xlsx"
```

### 翻译并保留格式

```
@产品手册.docx
翻译成英文，保留所有标题格式、表格和图片说明，保存为"产品手册_EN.docx"
```

### 生成会议纪要

```
以下是今天会议的录音转文字稿：
[粘贴文字]

整理成会议纪要，包含：参会人员、讨论事项、决议结果、待办事项（含负责人和截止日）
```

### 多文档合并对比

```
@报告_1月.docx @报告_2月.docx @报告_3月.docx
提取三份报告中的"销售数据"部分，合并成一份季度对比报告
```

### 文件夹自动归类

```
@下载文件夹/
扫描所有文件，按以下规则分类并移动：
- PDF → 文档/PDF
- 图片 → 素材/图片
- 表格 → 数据/Excel

执行前列出计划，让我确认后再移动
```

---

## 7. 信息整理与研究

### 网页内容提取

```
访问以下网页，提取所有竞品的价格信息，整理成对比表格：
[粘贴网址]
```

### 汇总散落笔记

```
@笔记文件夹/
扫描所有文件，找出所有带"待办"或"TODO"标记的内容，
汇总成按优先级排列的任务清单
```

### 生成项目周报

```
@项目文件夹/
读取本周新增和修改的文件，生成周报：本周完成事项、遇到的问题、下周计划
发给我预览后，我决定是否发出
```

### 数据分析报告

```
@销售数据.xlsx
分析数据，生成包含以下图表的 PDF 报告：
1. 各地区月度销售趋势
2. 产品品类占比
3. 同比增长率
```

---

## 8. 自动化重复任务

### 定时早报

```
每天早上 8:00，帮我：
1. 检查昨天的邮件摘要（需连接邮箱 MCP）
2. 汇总今天的日历事项
3. 整理未完成待办
4. 生成"今日工作简报"推送到 Slack
```

### 监控文件夹变更

```
监控 @项目文件夹/
每有新文件或修改时：
- 记录变更日志
- 如果是报告类文件，提取关键数字更新到"数据看板.xlsx"
```

### 批量生成个性化邮件

```
@客户名单.xlsx
为每个客户生成一封个性化的季度回顾邮件：
- 引用各自的数据（从表格读取）
- 使用公司标准邮件模板
- 保存为"客户名_季度邮件.docx"
```

---

## 9. Skill 技能包：一键切换专家模式

Skill 是预设的专业助手模式。调用后，Claude 会以对应专家的方式工作。

在对话中输入 `/技能名称 + 要求` 即可调用：

| Skill | 用途 | 调用示例 |
|-------|------|----------|
| `/chinese-writing` | 中文职场文档写作 | `/chinese-writing 写一封催款邮件给客户XX，金额10万，逾期30天` |
| `/docx` | 创建编辑 Word 文档 | `/docx 根据以下内容生成报告...` |
| `/pdf` | 处理 PDF 文件 | `/pdf 提取这份合同的关键条款` |
| `/xlsx` | 处理 Excel 表格 | `/xlsx 分析这份销售数据` |
| `/pptx` | 制作 PPT | `/pptx 把这份报告做成 10 页 PPT` |
| `/internal-comms` | 内部通讯写作 | `/internal-comms 写一份全员公告` |
| `/doc-coauthoring` | 协作文档编辑 | `/doc-coauthoring 审查并完善这份方案` |

输入 `/skills` 可查看所有已安装的 Skill。

**调用示例**：

```
/pptx
把以下季度总结内容制作成 16:9 PPT，专业商务风格，约 15 张幻灯片：
[粘贴内容]
```

```
/chinese-writing
整理以下会议录音要点，生成标准会议纪要：
[粘贴录音转文字内容]
```

---

## 10. Subagents：派专员处理复杂任务

Subagent 是一个独立运行的"专员 AI"——主对话把任务派给它，它单独处理，只把结果汇报回来。

**适合用的场景：**
- 需要分析大量文件（避免主对话"塞满"）
- 同时做多件独立的事（并行处理）
- 某类任务需要专门的视角（审查、分析、校对）

### 创建 Subagent

在以下位置新建一个 `.md` 文件：

- **所有项目可用**：`C:\Users\你的用户名\.claude\agents\专员名称.md`
- **仅当前项目**：`.claude\agents\专员名称.md`

文件内容格式：

```markdown
---
name: document-analyst
description: 分析文档内容，提取关键信息，输出结构化摘要
tools: Read, Glob
---

你是一位专业的文档分析师。
收到文档后，提取：核心结论、关键数据、待办事项。
输出控制在 300 字以内，使用结构化格式。
```

> `tools` 字段限定专员能用的工具。只读分析任务只需 `Read, Glob`；不需要写文件就不加 `Write`。

### 使用方式

建好后，在对话中直接指定：

```
用 document-analyst subagent 分析 @reports/ 下所有文件，汇总本月的关键数据
```

```
同时做两件事：
1. 用 document-analyst 分析 @合同文件夹/ 的所有合同
2. 用 document-analyst 分析 @会议记录/ 的本周会议记录
```

### 办公场景示例

| 专员名称 | tools | 用途 |
|---------|-------|------|
| `document-analyst` | Read, Glob | 批量提取文档关键信息 |
| `data-reviewer` | Read, Glob | 审查数据表格，找异常值 |
| `email-drafter` | Read | 根据背景资料起草邮件 |
| `contract-checker` | Read, Glob | 检查合同条款一致性 |

---

## 11. Hooks：事件自动触发

Hook 是"当某件事发生时，自动执行一个操作"的规则，配置一次永久生效。

**典型场景：**
- 每次启动时自动显示今天日期和待办提醒
- 每次 Claude 修改文件后自动记录日志
- 拦截危险操作（如阻止修改特定文件）

### 配置位置

打开或新建文件：`C:\Users\你的用户名\.claude\settings.json`

### 常用 Hook 示例

**示例一：启动时显示日期（最简单，推荐新手先试这个）**

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo 今天是 %DATE%"
          }
        ]
      }
    ]
  }
}
```

Mac/Linux 改为：`"command": "echo 今天是 $(date +%Y-%m-%d)"`

**示例二：每次 Claude 修改文件后记录日志**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "echo %DATE% %TIME% 修改了文件 >> C:\\claude-log.txt || true"
          }
        ]
      }
    ]
  }
}
```

**示例三：禁止 Claude 修改 `.env` 配置文件（阻断型）**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "echo %CLAUDE_FILE_PATH% | findstr /i \\.env && exit 1 || exit 0"
          }
        ]
      }
    ]
  }
}
```

> 配置修改后需**重启 Claude Code** 才生效。加 `|| true`（Mac/Linux）或 `|| exit 0`（Windows）可防止 hook 报错时阻断正常流程。

### 可触发的事件

| 事件 | 触发时机 |
|------|---------|
| `SessionStart` | 每次启动 Claude Code 时 |
| `PreToolUse` | Claude 使用工具（读/写/执行命令）之前 |
| `PostToolUse` | Claude 使用工具之后 |
| `UserPromptSubmit` | 你发送消息时 |

---

## 12. MCP：接入外部系统

MCP（Model Context Protocol）让 Claude 直接操作外部系统——Google Drive、Notion、数据库等，无需手动导出导入。

### 配置位置

打开或新建：`C:\Users\你的用户名\.claude\settings.json`，在其中加入 `mcpServers` 配置。

### 常用 MCP 安装示例

**文件系统扩展（访问指定目录）**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\你的用户名\\Desktop",
        "C:\\Users\\你的用户名\\Documents"
      ]
    }
  }
}
```

装好后，Claude 可直接访问桌面和文档目录，无需每次 `@` 引用。

**GitHub（读写代码仓库、查 Issue）**

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_你的token"
      }
    }
  }
}
```

**Google Drive（读写云盘文件）**

```json
{
  "mcpServers": {
    "gdrive": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-gdrive"]
    }
  }
}
```

首次使用时会弹出 Google 授权页面，登录后生效。

> 其他 MCP（Notion、Slack、数据库等）可在 GitHub 搜索 `awesome-mcp-servers` 找到完整列表。

### 安装通用步骤

```
1. 将配置段粘贴到 settings.json 的 "mcpServers" 里
2. 如需认证（Token/OAuth），按说明填入 "env" 字段
3. 重启 Claude Code
4. 测试：让 Claude 读取一个外部文件
```

### 安全注意事项

- **settings.json 含有 Token，不要上传到 GitHub 或分享截图**
- 优先只授予"只读"权限，确认无误再开放写权限
- 涉及删除操作时，Claude 仍会弹窗请你确认

---

## 13. 定时任务：让 AI 在后台自动工作

Routines 是运行在云端的定时任务，**关机也会自动执行**。

### 创建定时任务

在对话中输入 `/schedule`，然后描述任务：

```
创建每周五 16:00 的定时任务：
- 读取本周所有新增会议记录
- 提取行动项和负责人
- 生成"本周工作周报"
- 发送到 Slack #工作总结 频道
```

### 触发方式

| 方式 | 示例 |
|------|------|
| 定时触发 | 每天 8:30、每周一、每月 1 日 |
| 文件变更时触发 | 有新文件加入文件夹时 |
| 手动触发 | 随时一键执行预设任务 |

### 示例任务

**每日早报**：工作日 8:00，整合日历、邮件摘要、待办，生成简报推送到 Slack

**周报生成**：每周五 17:00，读取工作记录，按模板生成周报草稿

**合同到期提醒**：每天 9:00，检查合同表，找出 30 天内到期的合同发送提醒

---

## 14. Slack 集成

### 设置方法

1. 在 Slack 工作区安装 Claude Code App（需管理员权限）
2. 在需要使用的频道输入 `/invite @Claude`
3. 连接你的 Claude 账号

### 日常使用

直接在 Slack 中 @Claude 分配任务：

```
@Claude 帮我查上周的客户反馈文件，
统计各类问题出现次数，做成图表
```

### 典型工作流

```
同事在 Slack 发来数据需求
  ↓
你 @Claude "按需求处理 @数据文件.xlsx"
  ↓
Claude 后台处理，完成后在 Slack 回复结果
  ↓
你审查后决定是否分享给同事
```

---

## 15. Chrome 扩展：操作网页

在 Chrome 应用商店搜索 **Claude Code** 扩展安装后，可在浏览器中直接操作网页。

| 能做什么 | 示例 |
|----------|------|
| 提取网页数据 | 抓取竞品报价、供应商联系方式 |
| 自动填写表单 | 批量填写重复性申请表 |
| 页面自动化 | 自动翻页、点击、下载文件 |
| 内容分析 | 总结当前页面，提取关键信息 |

**使用方式**：打开扩展面板，描述你要在当前网页做的事：

```
提取这个页面上所有供应商的名称、联系方式和报价，整理成表格
```

启用方式：启动 Claude Code 时加上 `--chrome` 参数：

```powershell
claude --chrome
```

---

## 16. 最佳实践

### 推荐做法

**用文件夹管理工作** — 把相关文件放同一文件夹，启动时进入该目录，Claude 理解上下文更准确。

**写 CLAUDE.md 说明文件** — 在工作文件夹放一个说明文件，告诉 Claude 你的偏好和规范，每次启动自动读取：

```markdown
# 我的工作说明

## 我的角色
市场经理，负责品牌传播和内容策划

## 写作风格
- 正式但不生硬
- 多用数据支撑观点
- 段落不超过 100 字

## 文件命名规范
日期_类型_主题（如：20260520_报告_Q2营销总结）
```

**先看计划再执行** — 批量操作文件前，让 Claude 先列出执行计划，确认无误再执行。

**重复任务设为定时** — 手动做了 3 次以上的工作，值得设成定时任务。

**任务间用 `/clear` 换气** — 完成一个任务后，开始新任务前清空对话，避免旧内容干扰。

### 常见错误

| 错误 | 改进方式 |
|------|----------|
| 指令太模糊（"整理一下"）| 说清楚：输入是什么、怎么处理、输出什么格式 |
| 一次要求太多 | 拆成独立任务，一步一步来 |
| 不检查就执行 | 先看计划，再确认执行 |
| 反复纠正同一问题 | 纠正超 2 次就重新描述需求 |
| 忘记指定输出格式 | 明确说"保存为表格""输出 DOCX""不超过 500 字" |

---

## 17. 常见问题

**Q：不会编程，能用吗？**
完全可以。直接用中文说要做什么就行，不需要任何编程知识。

**Q：会不会误删我的文件？**
不会。修改文件前 Claude Code 都会展示计划并请你确认，按 `Esc` 随时终止。

**Q：用 DeepSeek API 安全吗？**
DeepSeek 的隐私政策与 Anthropic 类似，数据默认不用于训练。处理高度敏感数据前，建议查阅 DeepSeek 的企业服务协议。

**Q：和直接用 Claude 网页版有什么区别？**
网页版只能给建议，不能操作文件。Claude Code 能直接读写文件、执行自动化任务、设置定时运行。

**Q：配置的环境变量关机后失效怎么办？**
将变量写入系统永久环境变量。Windows：「编辑系统环境变量」→ 新建变量；Mac/Linux：写入 `~/.zshrc`，执行 `source ~/.zshrc` 生效。

**Q：定时任务一直在消耗配额吗？**
不是。定时任务只在实际执行时消耗，设置本身不消耗。

**Q：DeepSeek API 和 Anthropic Claude API 有什么不同？**
DeepSeek 是国产大模型，通过兼容接口对接 Claude Code。费用更低、国内访问更稳定，适合日常办公；Anthropic 原生 API 能力最全，适合有特殊需求的用户。

---

## 18. 资源链接

| 资源 | 地址 |
|------|------|
| DeepSeek 平台（获取 API Key） | [platform.deepseek.com](https://platform.deepseek.com) |
| DeepSeek × Claude Code 配置说明 | [api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code](https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code) |
| Claude Code 官方文档 | [code.claude.com/docs](https://code.claude.com/docs) |
| CLI 命令参考 | [code.claude.com/docs/en/cli-reference](https://code.claude.com/docs/en/cli-reference) |
| 斜杠命令参考 | [code.claude.com/docs/en/commands](https://code.claude.com/docs/en/commands) |
| Slack 集成说明 | [code.claude.com/docs/en/slack](https://code.claude.com/docs/en/slack) |
| Chrome 扩展说明 | [code.claude.com/docs/en/chrome](https://code.claude.com/docs/en/chrome) |

---

*基于官方文档整理 · 2026 年 5 月*
