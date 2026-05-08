---
name: gen-handoff
description: 分析当前项目，生成项目定制的 /handoff skill 到 .claude/skills/handoff/SKILL.md
user_invocable: true
---

分析当前项目，为其生成一个定制化的 `/handoff` skill，保存到项目的 `.claude/skills/handoff/SKILL.md`。

## 执行步骤

### 1. 收集项目信息

读取以下内容来了解项目：
- 项目根目录下的 `CLAUDE.md`（获取项目名称、描述、构建命令、架构）
- 如果有上级目录的 `CLAUDE.md` 也读取
- 当前 auto-memory 目录中的 `MEMORY.md`（获取 memory 目录的完整路径）
- `git log --oneline -5` 了解近期工作方向

### 2. 确定关键变量

从收集到的信息中提取：
- **项目名称**：从 CLAUDE.md 的标题或 Project Overview 提取
- **项目简述**：一句话描述项目是什么（技术栈 + 用途）
- **memory 目录绝对路径**：从对话上下文中 MEMORY.md 的加载路径推断
- **构建/测试命令**：从 CLAUDE.md 的 Build Commands 部分提取

### 3. 生成项目定制的 /handoff skill

在项目的 `.claude/skills/handoff/SKILL.md` 写入以下内容（将所有 `{{变量}}` 替换为实际值）：

````markdown
---
name: handoff
description: 生成 session 交接文件和 handoff prompt，用于跨 session 传递上下文
user_invocable: true
---

执行两件事：

## 一、写 memory 交接文件

在 `{{memory 目录绝对路径}}` 写一个 `handoff_<日期>_<简短主题>.md` 文件。

先回顾本 session 的完整对话历史，收集以下内容，然后写入文件：

```markdown
---
name: Handoff - <简短主题>
description: <日期> session 交接：<一句话概括做了什么>
type: project
---

## 完成事项

逐条列出本 session 完成的改动：
- **文件路径** — 做了什么改动 + 为什么这样决策（不是 what，是 why）

## 关键上下文

- 相关文档/配置文件路径
- 测试/构建命令（能复现当前状态的）
- 配置变更（.gitignore、settings、proto 等）
- 依赖关系（哪些改动必须一起部署）

## 踩坑记录

逐条列出遇到的问题和解决方案：
- **问题** → **原因** → **解决方式**
- 失败的方案也要记录（避免下次重蹈覆辙）

## Do & Don't

下个 session 必须遵守的约束：
- DO: ...
- DON'T: ...

## 待办清单

具体可执行的下一步（不写"继续开发"这种模糊描述）：
- [ ] 具体动作 + 涉及文件/模块
```

写完后更新 `MEMORY.md` 索引（如果已有同主题的旧交接条目，替换而非追加）。

## 二、覆盖写入项目根目录 `handoff.md`

将 handoff prompt 写入项目根目录的 `handoff.md`（覆盖已有内容），方便下次开新会话时直接读取。

内容格式：

```
你是 {{项目名称}} 项目的开发助手。{{项目简述}}

**上次进展**: <1-2句概括完成了什么>

**关键决策**:
  - <列出影响后续开发的决策>

**踩坑提醒**:
  - <最重要的2-3个坑>

**下一步**: <具体动作>

请先读取 memory 交接文件 `{{memory 目录绝对路径}}handoff_<对应文件名>.md`，然后继续用户指定的任务。
```

## 三、在对话中输出 handoff prompt

同时将上述内容直接输出到对话中，供用户复制使用。

## 执行要求

1. 交接文件内容必须从本 session 实际对话中提取，不要编造
2. 文件路径必须是完整路径
3. 待办清单的每一项必须可直接执行
4. 如果本 session 没有明显的待办事项，在待办清单中写"无待办，功能已完成"并注明验证方式
````

### 4. 验证

- 确认生成的 SKILL.md 中所有 `{{变量}}` 已被替换为实际值
- 确认 memory 目录路径正确（与 MEMORY.md 所在目录一致）
- 在对话中告知用户 skill 已生成，可以用 `/handoff` 调用

### 5. 试运行

生成完成后，立即执行一次生成好的 `/handoff` skill 来验证效果。
