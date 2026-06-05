---
name: new-artist
description: 在仓库 灵感/艺术家案例/ 路径下新增一位艺术家的事实层档案并提交 A 类 PR。触发词包括："新增艺术家"、"创建艺术家档案"、"帮我加一位艺术家"、"提交艺术家PR"。执行顺序：防重复检查 → 选定艺术家并等待确认 → 新建分支（必须从origin/main切出）→ 自主选定艺术家 → 读取模板 → 创建三件套档案 → Sync检查 → Commit并Push → Obsidian可见性处理 → 报告。每次只创建一位艺术家，每一步有问题必须停下报告，不得跳过或自动修复。
---

# 新增艺术家事实层档案并提交 A 类 PR

## 概述

本 Skill 用于在仓库 `灵感/艺术家案例/` 路径下新增一位艺术家的事实层档案，并提交 A 类 PR。

**核心约束**：
- **每次只创建一位艺术家，每位单独一条 PR**
- A 类新增和 B 类勘误不能混在同一条 PR 里，必须分开提交
- 每一步发现问题须立即停下报告，等待用户决定
- 不得自动修复、跳过或一次创建多位

> ⚠️ 历史教训（PR #81）：一次提交 12 位 A 类 + 1 位 B 类，导致：与 #85 撞路径 3 个对象、来源无法全面核查、A/B 类混用违反仓库规则，被管理员要求拆分和移除重叠内容。PR 越大，被打回的概率越高，修复成本越大。

**项目背景**：创作项目《之间》，核心议题为"广告对身体行为的无意识改写"，相关主题方向见步骤 1。

---

## 第 0 步：防重复检查（必须先做）

分别执行以下三项检查，合并结果得到完整的已有艺术家列表：

```bash
# (1) 列出本地已有艺术家文件夹名
ls 灵感/艺术家案例/

# (2) 查 upstream/main 同路径
git fetch upstream
git ls-tree -d --name-only upstream/main 灵感/艺术家案例/

# (3) 查 origin/main 同路径
git fetch origin
git ls-tree -d --name-only origin/main 灵感/艺术家案例/
```

三个来源取并集，后续所有候选必须不在此合并列表中。

**额外检查：已开但未合入的 PR 分支**

```bash
# 列出所有远程 PR 分支，检查是否有同名艺术家
git branch -r | grep submit/artist
```

查看这些分支里是否已有同名艺术家目录，有则不能重复提交。

> ⚠️ 历史教训（PR #85 批次）：Hans Haacke 同时出现在本 PR 和 #96，防重复检查只查了已合入 main 的内容，漏查了正在开着的 PR 分支，导致重复提交被管理员指出。

---

## 第 0.5 步：报告选定艺术家，等待确认

在执行任何文件创建之前，先告诉用户：

> "我准备选定的艺术家是 XXX，理由是……"

然后**停下来等用户回复确认**，确认没有其他并行任务在做同一位艺术家后，再继续。

---

## 第 0.6 步：新建独立分支（最关键步骤，防止 PR diff 污染）

> ⚠️ 核心原则：向 upstream 提 PR 时，GitHub diff 的基准是 `upstream/main`，不是 `origin/main`。必须从 `upstream/main` 切出新分支，否则 origin/main 比 upstream/main 多的所有 commit 都会被计入 PR diff。

> ⚠️ 历史教训（Martha Rosler PR）：从 `origin/main` 切出分支，origin/main 比 upstream/main 超前 ~44 个文件（11 位艺术家），导致 PR diff 包含大量无关内容，管理员看到的不是 3 个文件而是 44 个。

**第一：确认当前位置**

```bash
git branch --show-current
git status --short
```

- 有未提交改动就停下问用户

**第二：fetch 两个 remote**

```bash
git fetch upstream
git fetch origin
```

**第三：从 upstream/main 新建分支**

```bash
git checkout -b submit/artist-{艺术家名小写英文}-jun2026 upstream/main
```

- 必须显式指定 `upstream/main` 作为起点
- 禁止从 `origin/main` 或任何其他 PR 分支切出

**第四：验证分支起点干净（用 upstream/main 作基准）**

```bash
git diff --name-only upstream/main
git log upstream/main..HEAD --oneline
```

- 两条命令输出均必须为空
- 如果有任何文件或 commit 出现，立刻停下报告，不要继续

确认以上四步全部通过后再继续。

---

## 第 1 步：自主选定艺术家

根据以下主题方向，自行检索、判断并选定一位合适的艺术家——**不要从固定名单里选，要主动搜索**：

**主题方向**：
- 广告与身体规训
- 媒体对行为的无意识塑造
- 数字监控与算法控制
- 人与技术系统之间的权力关系
- 身份与记忆的媒介化构建
- 与《黑镜》世界观相近的艺术实践（反乌托邦媒体环境、注意力经济、屏幕社会）

**候选艺术家必须同时满足**：
1. 与上述至少一个主题方向有明确的实践或理论关联
2. 不在第 0 步得出的已有列表中
3. 是有据可查的真实艺术家，有公开的官网、美术馆页面或 Wikipedia 条目可引用

选定后告诉用户：选了谁、核心理由是什么、与《之间》方案哪个层面最相关。

---

## 第 2 步：读取必要文件

按顺序读取以下文件：

```
(1) 主页/_模板/艺术家事实层.md                          → 了解 frontmatter 字段和正文结构
(2) 灵感/艺术家案例/Hito Steyerl/Hito Steyerl.md        → 参考已有档案写法
(3) .gitmessage                                          → 获取 commit 模板
(4) CONTRIBUTING.md § Commit Message 规范               → 了解类型判断规则
```

---

## 第 3 步：创建三件套档案

### 需要创建的三个文件

> ⚠️ 历史教训（PR #90）：曾误建 `视角分支/视角分支.md` 作为第三个文件，被管理员打回。A 类 PR 三件套固定是以下三个，视角分支属于 C 类 PR，不在 A 类范围内。

```
灵感/艺术家案例/{艺术家名}/{艺术家名}.md          ← 主档案
灵感/艺术家案例/{艺术家名}/_assets/_SOURCES.md    ← 来源清单
灵感/艺术家案例/{艺术家名}/谱系来源.md            ← 谱系来源（A 类第三件，不是视角分支！）
```

### 谱系来源.md 要求

**frontmatter 必须使用仓库标准字段**，照此格式填写，不能自由发挥：

```yaml
---
type: artist-lineage
artist: {艺术家名}
parent: 灵感/艺术家案例/{艺术家名}/{艺术家名}
contributors: ["@qingqiushen80-hub"]
last_updated: YYYY-MM-DD
---
```

**`parent` 字段必须是纯字符串，禁止用 wikilink 语法**：

```yaml
# ✅ 正确
parent: 灵感/艺术家案例/Paolo Cirio/Paolo Cirio

# ❌ 错误——[[]] 会被 YAML 解析成嵌套列表
parent: [[Paolo Cirio]]
```

**禁止使用非标准 type 字段**，如 `type: genealogy`、`type: lineage` 等自造值。

> ⚠️ 历史教训（PR #134 Paolo Cirio）：`parent: [[Paolo Cirio]]` 被 YAML 解析器识别为嵌套列表而非字符串，被管理员要求改成标量写法 `parent: Paolo Cirio`。frontmatter 里的所有字段值禁止使用 `[[]]` wikilink 语法。

> ⚠️ 历史教训（PR #134 Paolo Cirio）：谱系来源.md 用了非标准 `type: genealogy`，被管理员要求改成 `type: artist-lineage`。frontmatter 字段必须和仓库已有谱系文件保持一致，不能自造。

**正文必须填实，不能只留占位骨架**，至少包含：
- `## 来源`：列出 1 条以上具体可回读链接（官网、机构馆藏页、展览页、严肃媒体）
- `## 贡献历史`：填写日期、贡献者 `@qingqiushen80-hub`、PR# 编号（初次填 `待定`，push 后第 5.7 步立刻回填真实编号）

**禁止**：
- 留 `## 待补充` 占位符
- 只写标题不写内容
- 用 Wikipedia 作为唯一来源

> ⚠️ 历史教训（PR #89）：谱系来源.md 提交时仍是占位骨架，`## 待补充` 未填实，被管理员要求补完。A 类三件套每个文件都必须有实质内容，不能交空壳。

### 主档案要求

**Frontmatter 所有必填字段**（name / nationality / born / medium / movements / key_works / significance 等）全部填完整：

- `depth` 填 `stub` 或 `概述`
- `contributors` 填 `["@qingqiushen80-hub"]`（必须有引号，不能写 `[@qingqiushen80-hub]`）
- **commit 前必须 grep 验证用户名拼写**：

```bash
grep -r "contributors:" 灵感/艺术家案例/{艺术家名}/ --include="*.md"
```

确认输出是 `["@qingqiushen80-hub"]`，不是 `@qingqiushen80`（缺 `-hub`）或其他变体

> ⚠️ 历史教训（PR #85 批次）：多个谱系来源.md 的 contributors 写成 `["@qingqiushen80"]`，缺少 `-hub` 后缀，被管理员指出。用户名必须完整写 `@qingqiushen80-hub`。

**YAML 格式强制规则**：`significance` 字段及所有含中文引号或英文双引号的字符串值，必须用**单引号**包裹：

```yaml
# ✅ 正确
significance: '提出"xxx"概念：...'

# ❌ 错误
significance: "提出"xxx"概念：..."
```

**正文必须包含**：
- 一句话定位
- 与本课程议题/概念的关联（写事实性关联，不写个人视角）

### _SOURCES.md 要求

- 至少填 1 条官网 / 美术馆 / e-flux / Frieze 等可回读来源
- **禁止以 Wikipedia 作为唯一或主要来源**——Wikipedia 只能作为辅助参考，必须另附官网或美术馆页面
- **来源必须是具体页面**（展览页、馆藏页、艺术家个人页），**不能是泛首页**（如 moma.org、metmuseum.org、hauserwirth.com 根目录）
- 所有 URL 必须实测验证，**必须贴出每条 URL 的 curl 返回状态码才能继续**，不得跳过：

```bash
curl -s -o /dev/null -w "%{http_code} %{url_effective}\n" --max-time 10 {URL}
```

返回 200 才保留；404 / 429 / 403 / 000 / timeout / blocked 必须换源，换完再验证，直到全部 200

- **`_SOURCES.md` 里不能写未经实测的状态声明**，如"URLs 200"、"已验证可访问"——只写实际 curl 跑出来的结果；如果某链接不可自动回读，如实标注"当前返回 403 / timeout，作为辅助背景保留"
- 每条来源后注明支撑范围，例如"支撑：bio / 展览 / 作品 / 奖项 / 机构收藏"

> ⚠️ 历史教训（PR #89 Cildo Meireles）：galerialuisastrina.com.br/artistas/cildo-meireles/ 提交时未实测，实际 404，被管理员要求换源。URL 验证不能靠"看起来合理"，必须跑 curl 并贴出结果。

> ⚠️ 历史教训（PR #156 Pilvi Takala）：`_SOURCES.md` 写了"URLs 200"，但实际 YBCA 返回 403、Wikipedia timeout，被管理员指出描述与检查结果不符。`_SOURCES.md` 里只能写真实状态，不能写结论性声明。

- 不得留"待补充"占位符
- 若本 PR 不归档图片，**上传者字段不能留空**，必须明确写："本 PR 不归档图片，上传者：@qingqiushen80-hub"

> ⚠️ 历史教训（PR #89）：`_SOURCES.md` 上传者字段留空，被管理员指出。即使不上传图片，也必须写清楚。

> ⚠️ 历史教训（PR #90）：曾用 Wikipedia 条目作为兜底主来源，被管理员要求替换。来源必须是官网、美术馆馆藏页、e-flux 等具备可回读性的来源。

> ⚠️ 历史教训（PR #85 修复轮）：MoMA / Met / Hauser Wirth 等机构首页被管理员点名为"泛入口"，需替换成具体展览或馆藏页。

### 贡献历史表

- 填写今日日期
- 贡献者写 `@qingqiushen80-hub`
- **PR# 字段**：初次提交时填 `待定`，push 后 GitHub 生成真实 PR 编号，必须立刻用修复 commit 回填真实编号（如 `#90`），不能留 `—` 或空白

> ⚠️ 历史教训（PR #90）：贡献历史表 PR# 填了 `—`，被管理员指出。正确做法：push 后确认 PR 编号，补一个修复 commit 把 `—` 改成 `#90`。

### 禁止事项

- 不写任何 AI 生成标记
- 不保留 `[[../../概念词典/...]]` 等仓库中不存在的 wikilink（改成普通文字）
- 不写 `[[谱系来源]]` 除非同目录真的有 `谱系来源.md`
- 不夹带图片文件（A 类 PR 不能包含图片）
- 不改动 `.gitignore`
- **绝对不能创建 `视角分支/视角分支.md`**——这是 C 类 PR 的文件，混入 A 类会导致 PR 类型冲突被打回
- **谱系来源.md 里禁止写 `[[视角分支/]]`**——A 类 PR 不创建视角分支目录，这个 wikilink 会成为死链；改成普通文字"视角分支"

> ⚠️ 历史教训（PR #85）：批量提交 10 位艺术家时，每位都附带了 `视角分支/视角分支.md`，导致 A 类 PR 混入 C 类内容，管理员无法按规则合入。视角分支必须单独用 C 类 PR 提交。

> ⚠️ 历史教训（PR #85 修复轮）：5 份谱系来源.md 里写了 `[[视角分支/]]`，但该目录不存在，成为 unresolved wikilink，被管理员要求修正。

---

## 第 4 步：Sync 检查

commit 前先跑以下命令并报告结果：

```bash
git status
git diff --name-only upstream/main
git log upstream/main..HEAD --oneline
```

**检查项**：
- `git status` 确认只有本次新建的三个文件处于未追踪状态
- `git diff --name-only upstream/main` 确认只有本次新建的 3 个文件，且**文件数与 PR body 文件清单一致**
- `git log upstream/main..HEAD` 确认只有本次一个 commit（如果还没 commit 则为空）
- 如果 diff 文件数超过 3 个，立刻停下报告，不要继续

> ⚠️ 历史教训（PR #85 修复轮）：PR body 文件清单只列了 10 个文件，漏了 5 份谱系来源.md，实际应为 15 个。Sync 检查时必须核对 PR body 文件数与 git diff 文件数一致。

**检查 trailing whitespace**：

```bash
git diff --check
```

必须无输出才能继续。有输出说明存在行尾空白，逐文件修复：

```bash
# 查看哪些行有问题
git diff --check

# 批量去除行尾空白
sed -i 's/[[:space:]]*$//' 灵感/艺术家案例/{艺术家名}/谱系来源.md
sed -i 's/[[:space:]]*$//' 灵感/艺术家案例/{艺术家名}/{艺术家名}.md
sed -i 's/[[:space:]]*$//' 灵感/艺术家案例/{艺术家名}/_assets/_SOURCES.md
```

修完后再跑一次 `git diff --check`，确认无输出。

> ⚠️ 历史教训（PR #136 Forensic Architecture）：谱系来源.md 多处行尾有 trailing whitespace，导致 `git diff --check` 失败被管理员退回。**`git diff --check` 必须无输出才能 commit。**

**检查 BOM**：确认所有新建 Markdown 文件开头不含 BOM 字符：

```bash
grep -rl $'^\xef\xbb\xbf' 灵感/艺术家案例/{艺术家名}/
```

有输出就说明有 BOM，用以下命令逐文件去除：

```bash
sed -i 's/^\xef\xbb\xbf//' {文件路径}
```

> ⚠️ 历史教训（某批次 PR）：多份 Markdown 文件第一行是 `﻿---`（含 BOM），导致 frontmatter 解析不稳，被管理员要求修正。写文件时必须确保编码为无 BOM 的 UTF-8。

发现多余文件或多余 commit，停下来告诉用户，**不要自动 stash、rebase 或 reset**。

---

## 第 4.9 步：push 前必须完成 pr-self-check（不得跳过）

**commit 之前**，必须逐条执行 `pr-self-check` skill 的所有检查项，并在报告里贴出每条检查的实际结果。

重点确认以下几项：

```bash
# 1. PR body 文件清单与真实 diff 逐条对齐
git diff --name-only upstream/main

# 2. PR# 不能是"待定"
grep -rn "PR#.*待定\|PR#.*—" --include="*.md" .

# 3. 谱系来源 frontmatter 标准字段
grep -rn "^type:\|^parent:\|^contributors:\|^last_updated:" --include="谱系来源.md" .
grep -rn "^parent:.*\[\[" --include="谱系来源.md" .

# 4. 谱系判断有来源支撑（无来源的降级为"待后续研究"）

# 5. URL 实测状态码
```

**所有检查项全部通过后才能执行 commit**。有任何一项未通过，必须先修完再 commit。

> ⚠️ 历史教训（PR #89 第三轮）：同样的三个问题（PR body 文件名错、来源描述不符、谱系判断无来源）在三次修复后仍然出现，根因是 push 前没有执行 pr-self-check，或执行了但没有对照结果修完就 push。

---

## 第 5 步：Commit 并 Push

读 `.gitmessage` 模板和 `CONTRIBUTING.md § Commit Message` 规范，按以下格式生成 commit message：

### Commit 标题格式

```
A: 新增 {艺术家名} 事实层档案
```

- 整行 ≤ 72 字符
- **标题第一个字符必须是 `A`，前面不能有任何空格或缩进**
- **标题只能有一个类型字母**，不能同时写 A+B 或其他组合；如果本次改动跨类型，拆成多个 PR
- 不以句号结尾
- 不用英文前缀（`feat:` / `fix:` 等）

> ⚠️ 历史教训（PR #89）：PR 标题前有多余空格，变成 ` A: 新增 Cildo Meireles 事实层档案`，被管理员要求修正。commit message 和 PR 标题必须顶格写，不能有前导空格。

> ⚠️ 历史教训（某批次 PR）：PR 标题同时写了 A 类新增和 B 类补充，不符合单一 `{类型}: 中文动词短语` 规范。A 类新增和 B 类勘误必须分开成两条 PR 提交。

### Commit 正文三段

```
## 改了什么
新建了 {艺术家名} 的事实层档案及配套文件。

## 文件清单
- 灵感/艺术家案例/{艺术家名}/{艺术家名}.md（新增）
- 灵感/艺术家案例/{艺术家名}/_assets/_SOURCES.md（新增）
- 灵感/艺术家案例/{艺术家名}/谱系来源.md（新增）

## PR 类型判断依据
新增 灵感/艺术家案例/{X}/{X}.md 对应 CONTRIBUTING.md 路径映射表
"新增艺术家事实层 folder note → A 类事实补充"
```

### 执行命令

```bash
git add 灵感/艺术家案例/{艺术家名}/
git commit
git push origin {当前分支名}
```

### PR body 禁止事项

- **不能保留模板残留话术**，如 `@教师 请审议`、`请管理员审核`等占位文字——PR body 只写真实内容，不留模板痕迹

> ⚠️ 历史教训（某 PR）：PR body 末尾残留 `@教师 请审议` 模板话术，被管理员要求清除。开 PR 时必须检查 body 里没有模板占位文字。

### Commit 绝对禁止

| 禁止内容 | 原因 |
|---------|------|
| footer 含 `🤖 Generated with` | 违反仓库规范 |
| footer 含 `Co-Authored-By: Claude` | 违反仓库规范 |
| 使用 `feat:` / `fix:` 等英文前缀 | 应用中文前缀 `A:` |
| 标题超 72 字符 | 超长 |
| 正文为空 / 未列文件清单 | 不合规 |
| 一次创建多位艺术家 | 每次只能一位 |
| 学生使用 `M:` 前缀 | 仅教师使用 |

---

## 第 5.5 步：确保文件在 Obsidian 可见（push 后必做，不等用户问）

push 完成后，**不等用户询问**，主动执行以下命令把文件复制到当前工作树，让 Obsidian 立即可见：

```bash
git checkout submit/artist-{艺术家名小写英文}-jul2026 -- "灵感/艺术家案例/{艺术家名}/"
```

- 这只是把文件复制到磁盘工作目录，**不要 commit 这次操作**
- 执行后确认 `灵感/艺术家案例/{艺术家名}/` 文件夹已出现在磁盘上
- 在报告里主动告知用户："文件已复制到工作目录，Obsidian 现在应该能看到 {艺术家名} 了"

> ⚠️ 历史教训：曾多次因为没有执行此步骤，导致用户在 Obsidian 里看不到新建的艺术家，必须主动问 agent 才触发修复。此步骤必须在 push 后主动执行，不能等用户发现问题再处理。

---

## 第 5.7 步：回填真实 PR#（push 后立刻做，不得跳过）

push 成功后，GitHub 会生成真实 PR 编号（如 `#127`）。**必须立刻**：

1. 打开 GitHub 确认 PR 编号
2. 在本地找到以下**三个文件**里的贡献历史表，把 `待定` 全部改成真实编号：
   - `灵感/艺术家案例/{艺术家名}/{艺术家名}.md`
   - `灵感/艺术家案例/{艺术家名}/谱系来源.md`
   - `灵感/艺术家案例/{艺术家名}/_assets/_SOURCES.md`
3. 新增一个修复 commit 并 push

> ⚠️ 历史教训（PR #136 Forensic Architecture）：`_SOURCES.md` 的贡献历史 PR# 仍为 `待定`，被管理员要求回填。三件套每个文件的贡献历史都需要回填，不只是主档和谱系来源。

```bash
# 修改文件后
git add 灵感/艺术家案例/{艺术家名}/
git commit -m "A: 回填 {艺术家名} 贡献历史 PR#"
git push origin {当前分支名}
```

> ⚠️ 这一步不能等、不能忘、不能留着"下次再补"——PR# 空着是机械门禁，管理员看到 `待定` 会直接要求修复。

> ⚠️ 历史教训（PR #90、#127）：两次在贡献历史表留 `待定` / `—`，push 后未回填真实 PR 编号，被管理员要求修复。此步骤已提升为独立强制步骤。

---

## 第 5.8 步：同步 GitHub PR body（每次 push 后必做）

每次 push（包括修复 commit）后，必须检查 GitHub PR body 是否与当前真实 diff 一致：

**检查项**：
- 文件清单是否列出当前 diff 里的**所有真实文件**（不多不少）
- 来源自检描述是否与当前文件里的**实际来源**一致
- 如果任何文件或来源在修复 commit 里发生了变化，**必须同步更新 PR body**
- **禁止在 PR body 写未经实测的验证声明**，如"全部经过 HTTP 验证"——只写实际做了的事

> ⚠️ 历史教训（PR #85 批次）：PR body 写了"全部经过 HTTP 验证"，但实际并未逐条 live 验证，被管理员要求改成更准确的来源说明。PR body 只能描述实际做了的事，不能写过强声明。

```bash
# 查看当前真实 diff 文件列表
git diff --name-only origin/main
```

对照输出逐一核对 PR body 文件清单，发现不一致立刻用 `gh pr edit` 更新。

> ⚠️ 历史教训（PR #90 修复轮）：修复 commit 把第三文件从 `视角分支/视角分支.md` 改成了 `谱系来源.md`，来源从 Wikipedia 换成了官网，但 PR body 没有同步，导致管理员看到的描述与实际 diff 不符，需要再次修复。**每次 push 后 PR body 必须与真实 diff 保持一致。**

---

## 第 6 步：报告

Push 成功后报告以下内容：

```
① 选定的艺术家及与《之间》方案的关联
② 新建的分支名及确认起点为 origin/main
③ 创建的三个文件完整路径
④ 完整 commit message 供用户核对格式
⑤ 所有来源 URL 已验证可访问
⑥ PR body 文件清单已与真实 diff 核对一致
```
