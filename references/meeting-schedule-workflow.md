# 会议安排与提醒工作流

本文件是 `lark-smart-schedule-reminder` 的自包含执行说明。它描述如何编排 `lark-calendar`、`lark-im`、`lark-task` 三类能力完成会议安排。

## 0. 决策边界

必须先确认再继续的情况：

- 用户没有给出参会人，且上下文也无法推断。
- 用户没有给出会议内容或标题，且无法从上下文生成合理标题。
- 用户给出的时间表达有歧义，例如“下班前”“晚点”“周五 3 点”但无法判断上午或下午。
- 忙闲查询有冲突，需要用户决定继续原时间还是改选推荐时间。
- 即将发送 IM 消息，但用户未确认收件人、发送身份或消息内容。

可以合理补全的默认值：

- 会议标题：从上下文生成；无法推断时用“会议”。
- 会议时长：无法推断时用 30 分钟。
- 无具体时间但有范围：进入 `+suggestion` 推荐时间，不直接反问。
- 会前提醒：默认会前 30 分钟。
- 任务负责人：默认当前登录用户。

## 1. 解析输入

把用户请求整理成结构化草案：

```text
标题：
内容/议程：
参会人或参会群组：
候选时间或明确时间：
时长：
地点/会议室：
通知对象：
提醒时间：
```

如果人员姓名未解析为 `ou_`，先使用已有通讯录能力或让用户确认唯一人选。不要把未确认的人名直接写入 `--attendee-ids`。

如果用户指定的是整个群组，先解析为群 `oc_` ID。群名搜索结果不唯一时，必须让用户确认具体群组。整个群组可以直接作为日程参会对象加入 `--attendee-ids`，不需要展开成每个群成员。

## 2. 时间处理

时间必须转换为用户所在时区的 ISO 8601，默认使用 `Asia/Shanghai`，除非用户另有说明。

推荐使用系统命令或脚本验证相对日期，避免心算错误：

```bash
date
```

明确时间示例：

```text
2026-04-22T15:00:00+08:00
2026-04-22T15:30:00+08:00
```

模糊时间示例：

```text
用户说“明天下午找半小时”
range_start = 明天 12:00:00+08:00
range_end = 明天 18:00:00+08:00
duration = 30
```

## 3. 忙闲查询

明确时间时，查询当前用户和核心参会人的忙闲：

```bash
lark-cli calendar +freebusy --start "<start_iso>" --end "<end_iso>"
lark-cli calendar +freebusy --start "<start_iso>" --end "<end_iso>" --user-id "<ou_xxx>"
```

模糊时间或有时间范围时，直接推荐时间：

```bash
lark-cli calendar +suggestion \
  --start "<range_start_iso>" \
  --end "<range_end_iso>" \
  --attendee-ids "<ou_or_oc_ids_comma_joined>" \
  --duration-minutes <minutes> \
  --format json
```

若参会人超过 5 人，优先查询当前用户和少数核心人员；群组参会人不用展开群成员逐个查询。若用户明确要求“查询群内所有人的忙闲”，先说明可能耗时并确认是否展开。

## 4. 冲突反馈

有冲突时，用清晰格式反馈：

```text
当前时间有冲突：
1. 张三：14:00 - 14:30 忙碌
2. 李四：14:30 - 15:00 忙碌

推荐可选时间：
1. 15:00 - 15:30
2. 16:00 - 16:30

请确认使用哪个时间段，或是否仍按原时间创建。
```

用户未确认前，不得调用 `calendar +create`。

## 5. 创建日程

日程创建命令：

```bash
lark-cli calendar +create \
  --summary "<meeting_title>" \
  --start "<start_iso>" \
  --end "<end_iso>" \
  --description "<agenda_or_context>" \
  --attendee-ids "<attendee_ids>"
```

注意：

- `summary` 不要包含时间、地点和人物。
- `description` 可以包含议程、背景、准备事项、相关链接。
- 整个群组作为参会对象时，将群 `oc_` ID 写入 `attendee-ids`。
- 如果有会议室，会议室 `omm_` ID 加入 `attendee-ids`。
- 创建失败时，不继续发送消息或创建提醒任务；先向用户说明失败原因。

## 6. 发送邀请通知

日程创建成功后，先确认通知内容：

```text
我将向以下对象发送通知：
收件人：张三、李四
内容：
会议已安排：<title>
时间：<start> - <end>
内容：<agenda>
日程链接：<event_url>
```

用户确认后发送：

```bash
lark-cli im +messages-send \
  --user-id "<ou_xxx>" \
  --text $'会议已安排：<title>\n时间：<start> - <end>\n内容：<agenda>\n日程链接：<event_url>' \
  --as user
```

群聊通知使用：

```bash
lark-cli im +messages-send \
  --chat-id "<oc_xxx>" \
  --text "<message>" \
  --as user
```

如果会议参会对象是整个群，默认优先向该群发送通知，而不是给群成员逐个私聊。

## 7. 创建会前提醒任务

提醒任务应包含会议标题、时间、参会人、准备事项和日程链接。截止时间建议设置为会议开始前 30 分钟，或用户指定的提醒时间。

```bash
lark-cli task +create \
  --summary "会前准备：<meeting_title>" \
  --description "<meeting_context>" \
  --assignee "<ou_current_user>" \
  --due "<reminder_due_iso>"
```

返回任务 `guid` 后设置提醒：

```bash
lark-cli task +reminder --task-id "<task_guid>" --set "30m"
```

如果任务创建失败，不影响已创建日程和已发送通知，但必须告知用户失败原因和可重试命令方向。

## 8. 完成汇报

最终回复包含：

```text
会议已安排：
标题：
时间：
参会人或参会群组：
日程链接：

通知：
已发送给：

会前提醒：
任务：
截止时间：
任务链接：
```

如果有失败步骤，追加“未完成事项”和“建议下一步”。
