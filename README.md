# gen-handoff

Claude Code skill：分析当前项目，自动生成项目定制的 `/handoff` skill，用于跨 session 传递上下文。

## 背景
人要去吃饭/睡觉/开会，但 Claude 还在跑任务？不要直接关掉，也不要让 session 空转等你回来（cache 1 小时过期，回来就是全价冷读）。
正确做法——跟人类交接任务一样，参考创建一个 handoff Skill，让任务能在 session 之间流转。

在你离开前追加一句提示词：
```
完成当前任务后 /handoff
```
Claude 会完成手头工作，然后：
1. 把状态持久化到 `memory/handoff-<日期>.md`
2. handoff提示词写入handoff.md
   
你回来后：新开 session → 读取handoff.md → 无缝继续。成本从 ¥6-8（冷读旧 session）降到 ¥1.3（新 session 读 handoff）。

## 安装

将本项目克隆到 Claude Code 的 skills 目录：

```bash
git clone <repo-url> ~/.claude/skills/gen-handoff
```

## 使用

在任意项目中执行：

```
/gen-handoff
```

会在项目的 `.claude/skills/handoff/SKILL.md` 生成定制化的 `/handoff` skill。之后在该项目中即可使用 `/handoff` 来生成 session 交接文件。

## 功能

- 自动读取项目的 `CLAUDE.md`、memory、git log 等信息
- 生成包含 memory 交接文件和 handoff prompt 的 `/handoff` skill
- 所有模板变量自动替换为项目实际值
- 生成后自动试运行验证
