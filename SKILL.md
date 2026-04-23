---
name: lark-smart-schedule-reminder
version: 1.0.0
description: "智能会议安排与会前提醒：解析会议意图、查询参会人忙闲、推荐可用时间、创建飞书日程、发送邀请通知并创建会前提醒任务。当用户说要安排会议、约会议、约时间开会、找时间沟通、预约会议或需要会议提醒时使用。"
metadata:
  requires:
    bins: ["lark-cli"]
    skills:
      - lark-calendar
      - lark-im
      - lark-task
---

# Smart Schedule Reminder

> 前置条件：先阅读本技能的 [`references/meeting-schedule-workflow.md`](references/meeting-schedule-workflow.md)。执行飞书写入操作前，还要遵循当前环境中的 `lark-shared` 认证、权限与安全规则。

本技能把“安排会议”封装为一个完整编排：先明确会议要素，使用 `lark-calendar` 查询忙闲和创建日程，再使用 `lark-im` 发送邀请通知，最后使用 `lark-task` 创建会前提醒任务。

## 触发场景

当用户表达以下意图时使用本技能：

- “帮我安排一个会议”
- “约一下我和张三明天下午沟通”
- “找个大家都有空的时间开会”
- “创建一个会议并提醒大家”
- “帮我预约会议，发通知，再建个会前待办”

## 核心原则

- 写入前确认：创建日程、发送消息、创建任务都属于写入操作。若用户未明确授权最终执行，需要先展示计划并等待确认。
- 信息缺失先确认：若无法确定会议时间、参会人或会议内容，并且无法基于上下文安全补全，必须先向用户确认。
- 冲突先反馈：查询忙闲后如有冲突，必须向用户说明冲突并推荐可选时间段，等用户确认后再创建日程。
- 时间必须准确：涉及相对日期、时区、时间戳和 ISO 8601 转换时，必须使用系统命令或脚本校验，不要凭记忆心算。
- 子技能优先：日程相关操作使用 `lark-calendar`，消息通知使用 `lark-im`，提醒任务使用 `lark-task`。

## 工作流

### 1. 解析会议意图

从用户输入中提取：

- 会议标题或内容
- 开始时间和结束时间，或候选时间范围
- 参会对象：用户使用 `ou_` 用户 ID；整个群组使用 `oc_` 群 ID；可混合传入
- 会议时长，缺省可按上下文推断，推断失败默认 30 分钟
- 是否需要会议室、地点、会议链接、重复规则
- 会前提醒时间，缺省建议为会前 30 分钟
- 邀请通知发送对象和发送身份，缺省优先发送给参会人本人

如果参会人、时间或内容缺失到无法安全执行，先向用户确认，确认后再进入下一步。

### 2. 查询相关人员忙闲

使用 `lark-calendar` 能力查询忙闲：

```bash
lark-cli calendar +freebusy \
  --start "<start_iso>" \
  --end "<end_iso>" \
  --user-id "<ou_xxx>"
```

多人会议需要分别查询核心参会人的忙闲。若参会对象包含整个群组，默认不展开群成员逐个查询忙闲；如用户要求精确查询，先确认核心成员或展开范围。若用户给的是模糊时间或时间范围，使用 `lark-calendar +suggestion` 推荐时间块：

```bash
lark-cli calendar +suggestion \
  --start "<range_start_iso>" \
  --end "<range_end_iso>" \
  --attendee-ids "ou_xxx,oc_xxx" \
  --duration-minutes 30 \
  --format json
```

### 3. 冲突处理与用户确认

如果忙闲查询发现冲突：

- 明确列出冲突人员和冲突时间段。
- 推荐 2 到 5 个可选时间段。
- 等用户选择或确认继续原时间。
- 用户确认前不得创建日程。

如果无冲突：

- 向用户确认最终会议标题、时间、参会人、地点/会议室、通知内容和提醒任务。
- 若用户最初已经明确要求“安排好/直接创建”，可把确认视为已包含创建授权，但发送 IM 通知仍需确认收件人与内容。

### 4. 创建飞书日程

用户确认最终时间段后，使用 `lark-calendar` 创建日程：

```bash
lark-cli calendar +create \
  --summary "<meeting_title>" \
  --start "<start_iso>" \
  --end "<end_iso>" \
  --description "<agenda_or_context>" \
  --attendee-ids "ou_xxx,oc_xxx"
```

需要会议室时，将选中的会议室 `omm_` ID 一并加入 `--attendee-ids`。如果用户指定整个群作为参会对象，将群 `oc_` ID 加入 `--attendee-ids`。重复日程使用 `--rrule`，且不要使用 `COUNT`，需要按日期转换为 `UNTIL`。

### 5. 发送邀请通知

日程创建成功后，使用 `lark-im` 给相关人员发送邀请通知。发送前必须确认收件人、内容和身份：

```bash
lark-cli im +messages-send \
  --user-id "ou_xxx" \
  --text $'会议已安排：<title>\n时间：<start> - <end>\n内容：<agenda>\n日程链接：<event_url>' \
  --as user
```

如果用户指定群聊或会议参会对象是整个群，改用 `--chat-id "oc_xxx"` 向群发送通知。需要精确保留换行时优先使用 `--text`。

### 6. 创建会前提醒任务

使用 `lark-task` 创建会前提醒任务。默认把任务分配给当前用户；如果用户要求提醒参会人，可以给指定负责人创建任务或添加协作者：

```bash
lark-cli task +create \
  --summary "会前准备：<meeting_title>" \
  --description "会议时间：<start> - <end>\n参会人：<attendees>\n准备事项：<agenda_or_checklist>\n日程链接：<event_url>" \
  --assignee "<ou_current_user>" \
  --due "<reminder_due_iso>"
```

如需设置任务提醒，在任务创建返回 `guid` 后调用：

```bash
lark-cli task +reminder \
  --task-id "<task_guid>" \
  --set "30m"
```

## 输出格式

执行完成后向用户汇报：

- 日程标题、时间、参会人和日程链接
- 通知发送对象和发送结果
- 会前提醒任务标题、截止时间、任务链接
- 如果某一步失败，说明已完成的步骤、失败原因和建议补救动作

## 权限

| 操作 | 所需 scope |
|------|-----------|
| 查询忙闲 / 推荐时间 | `calendar:calendar.free_busy:read` |
| 创建日程 / 添加参会人 | `calendar:calendar.event:create`, `calendar:calendar.event:update` |
| 发送 IM 通知 | `im:message`, `im:message.send_as_user` 或 bot 发送所需权限 |
| 创建 / 更新任务和提醒 | `task:task:write` |

## 参考

- [`references/meeting-schedule-workflow.md`](references/meeting-schedule-workflow.md)
- [`references/command-cheatsheet.md`](references/command-cheatsheet.md)
