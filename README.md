# gen-handoff

Claude Code skill：分析当前项目，自动生成项目定制的 `/handoff` skill，用于跨 session 传递上下文。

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
