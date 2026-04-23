# lark-smart-schedule-reminder

一个面向飞书/Lark 的智能会议安排与会前提醒 Skill。用户只需要用自然语言说一句“帮我约个会”，Agent 就可以按流程解析会议需求、查询参会人忙闲、创建飞书日程、发送邀请通知，并创建会前提醒任务。

## 项目背景

团队协作里，“安排一个会议”通常不是单一步骤，而是一串重复操作：确认时间、找参会人、查忙闲、处理冲突、创建日程、通知相关人员、再补一个会前提醒。对于高频沟通场景，这些步骤会不断打断工作流。

`lark-smart-schedule-reminder` 将这套流程封装成一个可复用的 Agent Skill，让 Agent 能基于飞书 CLI 自动编排日历、即时消息和任务能力，把“安排会议”从多步手工操作压缩成一句自然语言请求。

## 解决痛点

- 减少反复切换飞书日历、消息和任务应用的成本。
- 自动查询参会人忙闲，避免直接创建有冲突的会议。
- 支持把单个用户或整个飞书群组作为日程参会对象。
- 在发现时间冲突时，先向用户反馈并推荐可选时间段。
- 创建日程后自动发送会议通知，降低漏通知风险。
- 自动创建会前提醒任务，避免临近会议才想起准备材料。
- 通过 Skill 固化安全边界：写入操作前确认，缺失关键信息先追问。

## 功能框架

```text
用户自然语言请求
  |
  v
解析会议意图
  - 会议标题/内容
  - 时间或候选时间范围
  - 参会人或参会群组
  - 会议时长
  - 提醒时间
  |
  v
使用 lark-calendar 查询忙闲
  |
  +-- 有冲突：反馈冲突并推荐时间，等待用户确认
  |
  +-- 无冲突：进入创建流程
  |
  v
使用 lark-calendar 创建飞书日程
  |
  v
使用 lark-im 发送邀请通知
  |
  v
使用 lark-task 创建会前提醒任务
```

核心文件：

- `SKILL.md`：Skill 入口文件，定义触发场景、核心原则和主流程。
- `references/meeting-schedule-workflow.md`：完整会议安排编排流程。
- `references/command-cheatsheet.md`：常用飞书 CLI 命令速查。

## 群组参会支持

本 Skill 支持把整个飞书群组作为会议参会对象。适用表达包括：

```text
明天下午 3 点给产品群安排一个需求评审会
```

处理规则：

- 如果用户指定的是具体人员，Agent 应解析为用户 `open_id`，格式通常为 `ou_xxx`。
- 如果用户指定的是整个群，Agent 应解析为群 `chat_id`，格式通常为 `oc_xxx`，并把该群 ID 写入日程参会人。
- 创建日程时，`lark-cli calendar +create --attendee-ids` 支持混合传入用户和群组，例如 `ou_xxx,oc_xxx`。
- 给整个群发送通知时，使用 `lark-cli im +messages-send --chat-id "oc_xxx"`。
- 群组参会场景下，默认不展开群成员逐个查询忙闲；如需精确到群内具体成员，应让用户指定核心参会人或确认是否展开查询。

示例命令：

```bash
lark-cli calendar +create \
  --summary "需求评审会" \
  --start "2026-04-24T15:00:00+08:00" \
  --end "2026-04-24T15:30:00+08:00" \
  --description "产品群需求评审。" \
  --attendee-ids "oc_xxx"

lark-cli im +messages-send \
  --chat-id "oc_xxx" \
  --text "会议已安排：需求评审会" \
  --as user
```

## 前置依赖

安装本 Skill 前，请先安装并配置飞书 CLI。

飞书 CLI 地址：[https://github.com/larksuite/cli.git](https://github.com/larksuite/cli.git)

安装和配置飞书 CLI 后，请确保本地可以运行：

```bash
lark-cli --help
```

同时需要完成飞书应用配置和授权。涉及日历、消息和任务操作时，通常需要以下能力：

- 查询忙闲和创建日程：`calendar`
- 发送消息通知：`im`
- 创建会前提醒任务：`task`

如果执行过程中遇到权限不足，请根据 `lark-cli` 返回的提示补充对应 scope 或重新授权。

## 安装方式

### 方式一：让 Agent 自主安装

如果你的 Agent 支持从 GitHub 仓库安装 Skill，可以打开本项目地址后，对 Agent 发送类似下面的一句话：

```text
请从 https://github.com/chenningling/lark-smart-schedule-reminder.git 安装这个飞书智能会议安排 Skill。安装前先确认本机已安装并配置 lark-cli：https://github.com/larksuite/cli.git
```

Agent 应完成以下动作：

- 检查 `lark-cli` 是否可用。
- 克隆或下载本仓库。
- 将 `lark-smart-schedule-reminder` 技能目录复制到当前 Agent 的技能安装目录。
- 读取 `SKILL.md`，确认依赖 `lark-calendar`、`lark-im`、`lark-task` 可用。

### 方式二：手动 clone 后安装

```bash
git clone https://github.com/chenningling/lark-smart-schedule-reminder.git
```

然后将仓库中的 `lark-smart-schedule-reminder` 目录复制到你的 Agent 技能目录。不同 Agent 的目录可能不同，请以实际产品文档为准。常见示例：

```bash
# Codex / OpenAI Agent 常见目录示例
cp -R lark-smart-schedule-reminder/lark-smart-schedule-reminder ~/.codex/skills/

# 其他 Agent 常见目录示例
cp -R lark-smart-schedule-reminder/lark-smart-schedule-reminder ~/.agents/skills/
```

安装完成后，重启 Agent 或刷新技能索引。

## 使用示例

用户可以直接对 Agent 说：

```text
明天下午 3 点给xxx安排一个 AI 产品经理会议
```

也可以给整个群安排会议：

```text
明天下午 3 点给产品群安排一个需求评审会
```

Agent 会按流程：

- 解析会议标题、参会人或参会群组、时间。
- 查询参会人忙闲。
- 如果有冲突，推荐其他可选时间。
- 用户确认后创建飞书日程。
- 给参会人发送会议通知。
- 如果参会对象是群组，向群聊发送会议通知。
- 创建会前提醒任务。

## 安全规则

- 创建日程、发送消息、创建任务都属于写入操作，执行前应向用户确认。
- 如果参会人、时间或会议内容无法唯一确定，应先询问用户。
- 如果群名搜索结果无法唯一确定，应先让用户确认具体群组。
- 如果忙闲查询发现冲突，应先反馈冲突并等待用户选择。
- 发送 IM 通知前，应确认收件人、发送身份和消息内容。
- 时间换算应以用户所在时区为准，默认使用 `Asia/Shanghai`。

## 适用场景

- 个人助理式会议安排。
- 团队内部协调会议时间。
- 给整个飞书群组安排会议并发送群通知。
- 面试、评审、需求沟通、项目同步等常见会议创建。
- 需要“日程 + 通知 + 会前任务”一体化处理的飞书自动化场景。

## License

This project is licensed under the [MIT License](LICENSE).
