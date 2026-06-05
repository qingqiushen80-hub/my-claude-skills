---
name: pr-self-check
description: 在提交 GitHub PR 之前，使用此 skill 对本次提交进行全面自检。触发词包括："提交PR"、"开PR"、"push之前检查"、"PR自检"、"帮我检查PR"。执行顺序：分支确认 → 同步main → diff范围核查 → 越界文件检查 → 贡献者信息 → 死链扫描 → 来源质量 → commit格式 → 最终校验。每一步有问题必须停下报告，不得跳过或自动修复。
---

# GitHub PR 提交前自检清单

## 概述

本 Skill 用于在提交 PR 前对本地仓库进行全面自检，避免重复犯错。每一步发现问题须立即停下报告，等待用户决定，不得自动修复或跳过。

**适用仓库**：`ai-workflow-dataset-course-repo`
**适用用户**：`@qingqiushen80-hub`
**上游地址**：`https://github.com/TAFA-SAIA/ai-workflow-dataset-course-repo.git`

---

## 第 0 步：确认所在分支（防止分支叠加）

```bash
git branch --show-current
git log origin/main..HEAD --oneline
```

**必须确认**：
- 当前在 PR 的原分支上，不能在 fork 的 `main` 分支
- 如果在 `main`，立刻停下问用户，不要自动切换
- 查看 `git log origin/main..HEAD`，确认本分支的起点是 `origin/main`，而不是其他未合并的 PR 分支
- 如果发现分支起点是另一个 PR 分支（如 `submit/artist-cases-may2026`），立刻停下报告，这意味着本 PR 叠入了其他 PR 的内容

> ⚠️ 历史教训：曾因从旧 PR 分支（而非 origin/main）新建分支，导致 PR diff 叠入其他批次的 43 个文件。每次必须核查分支起点。

---

## 第 1 步：安全同步最新 main

```bash
git status --short
```

- 有未提交改动就停下问用户，不要自动 stash

```bash
git remote -v
```

- `origin` 必须是用户的 fork
- `upstream` 必须是 `https://github.com/TAFA-SAIA/ai-workflow-dataset-course-repo.git`
- 没有 upstream 时才执行：`git remote add upstream https://github.com/TAFA-SAIA/ai-workflow-dataset-course-repo.git`

```bash
git fetch upstream && git fetch origin
git merge upstream/main --no-edit
```

**禁止使用**：`git reset --hard` / `git rebase` / `git commit --amend` / `git push --force` / `git checkout upstream/main -- .` / 整文件覆盖

- 出现冲突：立刻停下，列出冲突文件，不要自动选 ours/theirs；只做最小行级修补，保留自己的新增内容
- merge 完成后，必须检查 GitHub PR 的合并状态：

```bash
gh pr view --json mergeStateStatus -q '.mergeStateStatus'
```

- 返回 `CLEAN` 才可以继续
- 返回 `DIRTY` 说明仍有未解决冲突，立刻停下处理冲突后再 push

> ⚠️ 历史教训：merge upstream/main 后出现冲突未完整解决，GitHub 显示 `mergeStateStatus=DIRTY`，PR 无法合入，被管理员退回。merge 之后必须检查合并状态，不能假设"merge 成功 = 无冲突"。

> ⚠️ 如果当前分支已经包含最新 main（PR 说明里有注明），跳过同步步骤。

---

## 第 2 步：检查 PR diff 范围（防止多 PR 内容叠加）

```bash
git diff --name-only origin/main
git log origin/main..HEAD --oneline
```

**检查项**：
- 列出本次 PR 修改的所有文件，**逐条对比** PR body 声明的文件清单——不只是数量，文件名也必须一致
- PR body 里写的每个文件路径，必须在 `git diff --name-only` 输出里找到对应项；多余的或缺失的都要修正
- PR body 的来源自检描述必须与当前文件里的实际来源一致（如 body 写"含 Wikipedia"但文件已移除，必须更新 body）
- **PR body 不能有模板残留话术**，如 `@教师 请审议`、`请管理员审核` 等占位文字

```bash
# 检查模板残留
gh pr view --json body -q '.body' | grep -E "@教师|请审议|请管理员"
```

有输出就必须清除后再 push。

- 确认没有包含其他尚未合并 PR 的 commit
- 如果 diff 文件数量远超预期（如声称新增 1 位艺术家但 diff 有 40+ 文件），立刻停下报告，不要自行清理

> ⚠️ 历史教训（PR #89 Cildo Meireles）：PR body 文件清单仍写 `视角分支/视角分支.md`，但实际 diff 已是 `谱系来源.md`；body 来源说明写"MoMA、Wikipedia"，但文件已移除 Wikipedia。PR body 必须和真实 diff **逐条对齐**，不只是数量对。

> ⚠️ 历史教训：PR #90 声称只新增 Harun Farocki，实际 diff 有 43 个文件、11 个艺术家目录，原因是分支从旧 PR 分支切出而非从 origin/main 切出。

---

## 第 3 步：越界文件检查

扫描 diff 中是否包含以下禁止修改的文件：

- `.gitignore`（教师维护文件，学生 PR 绝对不能动）
- 课程文件 / 模板文件
- 其他艺术家的档案文件

**A 类 PR 额外检查**：
- 是否夹带了图片文件（`.jpg` / `.png` / `.gif` 等）
- 图片必须单独用 F 类 PR 提交，不能混在 A 类里

> ⚠️ 历史教训：曾多次误改 `.gitignore`，曾在 A 类 PR 夹带图片文件，均被打回。

---

## 第 4 步：PR 类型判断（路径 → 类型映射）

根据 diff 文件路径自动判断 PR 类型，**不依赖用户报类型**：

| 改动的文件路径 | PR 类型 |
|------|------|
| `灵感/艺术家案例/{X}/{X}.md`（新增） | **A** 事实补充 |
| `灵感/理论与策展人物/{X}/{X}.md`（新增） | **A** 事实补充 |
| `灵感/文献与报告/{X}/{X}.md`（新增） | **A** 事实补充 |
| `灵感/社会议题池/{X}/{X}.md`（新增） | **A** 事实补充 |
| `灵感/概念词典/{X}.md`（新增） | **A** 事实补充 |
| 已有 `{名}.md` 的细节修改（年份/媒介/链接/拼写） | **B** 事实勘误 |
| `灵感/艺术家案例/{X}/视角分支/@{你}.md`（新增） | **C** 视角公开 |
| `灵感/理论与策展人物/{X}/视角分支/@{你}.md`（新增） | **C** 视角公开 |
| `灵感/文献与报告/{X}/视角分支/@{你}.md`（新增） | **C** 视角公开 |
| `课程/AI工作流与数据集/概念梳理/辩证议题/@{你}·反对XXX.md`（新增） | **D** 方法论辩证 |
| `Agent/Skill/@{你}-{skillname}/`（新增/改） | **E** Skill/Workflow |
| 任何 `_assets/` 下的图片/PDF/元数据（新增/改） | **F** 资料补充 |

**判断规则**：
- 改动跨多类（如同时改事实内容和 `_assets/`）→ 立刻停下，告知用户需要拆成多个 PR
- 改动跨多个艺术家/议题 → 立刻停下，告知用户需要拆成多个 commit
- 路径不在表内 → 停下来问用户，不要瞎猜

---

## 第 5 步：贡献者信息检查

```bash
grep -r "contributors:" --include="*.md" .
```

**必须满足**：
- `contributors` 字段值为 `["@qingqiushen80-hub"]`，不能是其他用户名（如 `@LEGION`）
- frontmatter 里 `@` 开头的值必须写成 `["@qingqiushen80-hub"]`，不能写 `[@qingqiushen80-hub]`（否则 Obsidian 会把整段 properties 判成无效）
- 贡献历史段落中的 PR# 是真实 PR 编号，不能是"初始化"、空白或**"待定"**

```bash
grep -rn "PR#.*待定\|PR#.*—\|PR#.*初始化" --include="*.md" .
```

有输出就停下，必须回填真实编号。

- `谱系来源.md` 包含规范的 `## 来源` 和 `## 贡献历史` 段落
- `谱系来源.md` frontmatter 必须通过以下检查：

```bash
# type 必须是 artist-lineage
grep -rn "^type:" --include="谱系来源.md" .

# parent / contributors / last_updated 必须存在
grep -rn "^parent:\|^contributors:\|^last_updated:" --include="谱系来源.md" .

# parent 不能含 [[]]（wikilink 语法会被 YAML 解析成嵌套列表）
grep -rn "^parent:.*\[\[" --include="谱系来源.md" .
```

- `type` 必须是 `artist-lineage`，不能是 `lineage` / `genealogy` 等自造值
- `parent` 必须是纯字符串路径，不能含 `[[]]`
- `contributors` 和 `last_updated` 不能缺失

> ⚠️ 历史教训：曾出现 `contributors: ["@LEGION"]` 错误用户名，被管理员打回。

---

## 第 6 步：_SOURCES.md 占位检查

```bash
grep -r "待补充" --include="*.md" .
```

- 不能有 `（待补充）` 占位符
- 若本 PR 不归档图片，必须明确写："本 PR 不归档图片"
- 若有图片来源，必须逐项填写：来源 URL、版权说明、上传者 `@qingqiushen80-hub`、日期

---

## 第 7 步：内部 wikilink 死链检查

扫描本次新增/修改文件中所有 `[[...]]` 链接：

**检查项 1：谱系来源链接**
- 写了 `[[谱系来源]]` 的文档，检查同目录下是否真的有 `谱系来源.md`
- 没有就必须：要么补文件，要么删掉这句话
- `谱系来源.md` 正文里每一条具体谱系判断（如"与 Oiticica / Clark 有关联"）必须在来源段有对应的可回读链接支撑；没有直接来源的判断必须降级为"待后续研究"，不能写成确定性陈述

> ⚠️ 历史教训（PR #89 Cildo Meireles）：谱系来源.md 写了 Oiticica / Clark / Hans Haacke 等具体谱系判断，但来源段只剩 MoMA 与 Galeria，无法支撑这些判断，被管理员要求补充来源或降级。

**检查项 2：概念词典 / 社会议题池路径**
- `[[../../概念词典/...]]` 和 `[[../../社会议题池/...]]` 的目标路径是否在仓库中存在
- 不存在的路径改成普通文字，不保留死链

**检查项 3：_assets/ 目录下的相对路径层级**
- `_assets/` 目录回到仓库根目录需要 **4 级**：`../../../../`
- 常见错误：写成 `../../../`（少一级）

列出所有死链，等用户决定如何处理。

---

## 第 8 步：外部来源 URL 质量检查

```bash
grep -rhoE 'https?://[^)>" ]+' . --include="*.md" | sort -u | while read url; do
  code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$url")
  echo "$code $url"
done
```

**必须把每条 URL 的实际状态码贴出来**，不接受"已验证"、"URLs 200"等结论性声明——必须有命令输出作为证据。

**必须修复**：
- 返回 404 的链接
- 返回 403 / timeout / 000 的链接：如果确实无法自动回读，必须在 `_SOURCES.md` 里如实标注"当前返回 403，作为辅助背景保留"，不能写成"200 可访问"
- 首页级 URL（只到域名根目录，没有具体页面路径）
- 泛化来源表述：如"相关文献"、"相关记录"，必须换成具体 URL 或明确出版信息
- `_SOURCES.md` 里的状态说明必须与实际 curl 结果一致；**PR body 自检项也必须同步写真实检查结果**

> ⚠️ 历史教训（PR #156 Pilvi Takala 第二轮）：`_SOURCES.md` 写了"URLs 200"，但第二次检查仍发现 YBCA 返回 403、Wikipedia timeout。pr-self-check 必须强制贴出 curl 实际输出，不能只写结论。

**必须注意**：
- Wikipedia 不能作为核心来源，只能作为辅助参考
- e-flux / Academia.edu / Frieze / Comedy Central 等链接需实测可访问后才保留

> ⚠️ 历史教训：曾出现 Hans Haacke 的 Guggenheim URL、Krzysztof Wodiczko 的 MIT Media Lab URL 等 404 链接被管理员指出。

---

## 第 9 步：Commit 格式检查

提交前确认 commit message 符合仓库规范：

**标题格式**：
```
{类型字母}: {中文动词短语}
```
- 类型字母 A-F，整行 ≤ 72 字符，动词短语不以句号结尾

**正文结构（强制三段）**：
```
## 改了什么
{1-3 句话，具体动作 + 对象 + 为什么改}

## 文件清单
- {path}（新增 / 改 / 删除）

## PR 类型判断依据
{为什么是 X 类，基于文件路径对照映射表}
```

**绝对禁止**：
- ❌ 英文前缀（`feat:` / `fix:` / `chore:` / `docs:`）
- ❌ 标题无类型前缀
- ❌ 标题超 72 字符
- ❌ 正文为空 / 只有标题 / 未列文件清单
- ❌ AI footer（`🤖 Generated with Claude Code` / `Co-Authored-By: Claude`）
- ❌ 学生使用 `M:` 前缀（仅教师使用）

---

## 第 10 步：最终校验

```bash
git diff --check
```

确认无空白错误后，输出汇总报告：

```
【PR 自检报告】
① 本次 PR 实际修改文件数：XX 个
② 分支起点确认：从 origin/main 切出 ✅ / ❌
③ 发现问题清单：[问题列表]
④ 已修复项：[已修复内容]
⑤ 需用户决定的项：[待决定内容]
```

---

## 绝对禁止事项

| 禁止操作 | 原因 |
|---------|------|
| `git reset --hard` | 会丢失本地工作 |
| `git push --force` | 会覆盖远程历史 |
| `git rebase` | 会改写 commit 历史 |
| `git commit --amend` | 会改写已有 commit |
| `git checkout upstream/main -- .` | 整文件覆盖，危险 |
| 自动解决冲突（ours/theirs） | 可能丢失内容 |
| 自动 `git stash / stash pop` | 可能打乱工作状态 |
| 新开 PR 代替原 PR | 直接在原分支 push，GitHub 自动更新 |
| 发现叠加其他 PR 内容时自行清理 | 必须先列出问题问用户 |

---

## 常见错误速查表

| 错误类型 | 具体表现 | 修复方式 |
|---------|---------|---------|
| **分支叠加** | 新 PR diff 包含其他未合并 PR 的文件 | 检查分支起点，确保从 origin/main 切出 |
| 越界修改 | 改了 `.gitignore` | 从 diff 中撤回该文件 |
| 越界修改 | A 类 PR 夹带图片 | 移除图片，后续 F 类 PR 单独提交 |
| 贡献者错误 | `contributors: ["@LEGION"]` | 改为 `["@qingqiushen80-hub"]` |
| 贡献者格式错误 | `[@qingqiushen80-hub]` 无引号 | 改为 `["@qingqiushen80-hub"]` |
| 死链 | 写了 `[[谱系来源]]` 但无对应文件 | 补文件或删掉该句 |
| 死链 | `[[../../概念词典/...]]` 路径不存在 | 改成普通文字 |
| 路径层级错误 | `_assets/` 下用 `../../../` | 改为 `../../../../` |
| 来源不可追溯 | 写"相关文献" | 换成具体 URL 或出版信息 |
| 来源失效 | 404 链接 | 换成可访问的官方页面 |
| 占位未填 | `_SOURCES.md` 有 `（待补充）` | 写明内容或"本 PR 不归档图片" |
| PR 范围混乱 | diff 文件数远超预期 | 停下报告，不要自行清理 |
| Commit 格式错误 | 用了 `feat:` 等英文前缀 | 改为 `A:` / `B:` 等中文类型前缀 |
| 修复方式错误 | 关闭旧 PR 重新开新 PR | 在原分支继续 push，GitHub 自动更新 |
