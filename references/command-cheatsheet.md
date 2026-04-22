# 命令速查

本文件汇总 `lark-smart-schedule-reminder` 常用命令。执行前仍需根据用户确认后的真实参数替换占位符。

## 日历：查询忙闲

```bash
lark-cli calendar +freebusy \
  --start "2026-04-22T14:00:00+08:00" \
  --end "2026-04-22T15:00:00+08:00" \
  --user-id "ou_xxx"
```

## 日历：推荐时间

```bash
lark-cli calendar +suggestion \
  --start "2026-04-22T12:00:00+08:00" \
  --end "2026-04-22T18:00:00+08:00" \
  --attendee-ids "ou_xxx,ou_yyy" \
  --duration-minutes 30 \
  --format json
```

## 日历：创建日程

```bash
lark-cli calendar +create \
  --summary "需求沟通" \
  --start "2026-04-22T15:00:00+08:00" \
  --end "2026-04-22T15:30:00+08:00" \
  --description "讨论需求背景、范围和下一步分工。" \
  --attendee-ids "ou_xxx,ou_yyy"
```

## IM：发送邀请通知

```bash
lark-cli im +messages-send \
  --user-id "ou_xxx" \
  --text $'会议已安排：需求沟通\n时间：2026-04-22 15:00 - 15:30\n内容：讨论需求背景、范围和下一步分工。' \
  --as user
```

## 任务：创建会前提醒

```bash
lark-cli task +create \
  --summary "会前准备：需求沟通" \
  --description "会议时间：2026-04-22 15:00 - 15:30\n准备事项：确认需求背景、范围和问题清单。" \
  --assignee "ou_current_user" \
  --due "2026-04-22T14:30:00+08:00"
```

## 任务：设置提醒

```bash
lark-cli task +reminder \
  --task-id "<task_guid>" \
  --set "30m"
```

## 写入前确认话术

```text
我将按以下信息创建会议、发送通知并创建会前提醒：
标题：
时间：
参会人：
通知对象：
提醒任务：

请确认是否执行。
```
