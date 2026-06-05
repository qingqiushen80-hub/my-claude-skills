# my-claude-skills

个人 Claude Agent Skill 合集。

## Skills

### new-artist
在仓库 `灵感/艺术家案例/` 路径下新增一位艺术家的事实层档案并提交 A 类 PR。

**触发词**：「新增艺术家」「帮我加一位艺术家」「创建艺术家档案」

### pr-self-check
提交 GitHub PR 之前，对本次提交进行全面自检（10 步检查清单）。

**触发词**：「PR自检」「push之前检查」「帮我检查PR」

### batch-artist
并行创建多位艺术家事实层档案并分别提交 A 类 PR。

**触发词**：「批量新增艺术家」「同时创建多位艺术家」

## 使用方式

把需要的 Skill 文件夹复制到项目的 `.claude/skills/` 目录下，Claude Code 会自动加载。
