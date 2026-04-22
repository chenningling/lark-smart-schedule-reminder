# lark-smart-schedule-reminder

智能会议安排与会前提醒 Skill。

## 功能

- 解析用户的会议安排意图。
- 使用 `lark-calendar` 查询忙闲、推荐时间并创建日程。
- 使用 `lark-im` 向相关人员发送邀请通知。
- 使用 `lark-task` 创建会前提醒任务。

## 触发

当用户说要“安排会议”“约会议”“找时间开会”“预约会议并提醒”等场景时使用。

## 文件

- `SKILL.md`：技能入口和执行规则。
- `references/meeting-schedule-workflow.md`：完整编排流程。
- `references/command-cheatsheet.md`：常用命令速查。
