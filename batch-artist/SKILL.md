---
name: batch-artist
description: 并行创建多位艺术家事实层档案并分别提交 A 类 PR。触发词包括："批量新增艺术家"、"同时创建多位艺术家"、"并行提交艺术家PR"。执行顺序：统一防重复检查 → 分配艺术家名单 → 等待确认 → 并行创建各艺术家档案。每位艺术家独立分支、独立PR，互不干扰。
---

# 批量并行创建艺术家事实层档案

## 核心原则

- **统一检查，分散执行**：防重复检查和艺术家分配只做一次，之后各任务完全独立
- **每位艺术家一条分支、一个 PR**，绝不混在一起
- **所有分支必须从 `upstream/main` 切出**，不从 `origin/main` 切出
- 发现任何问题立刻停下报告，不自动修复

---

## 第 0 步：统一防重复检查（只做一次，所有任务共用结果）

```bash
# 同步两个 remote
git fetch upstream
git fetch origin

# (1) 本地已有艺术家
ls 灵感/艺术家案例/

# (2) upstream/main 已有
git ls-tree -d --name-only upstream/main 灵感/艺术家案例/

# (3) origin/main 已有
git ls-tree -d --name-only origin/main 灵感/艺术家案例/

# (4) 所有正在开着的 PR 分支
git branch -r | grep submit/artist
# 逐一检查这些分支里是否有艺术家目录
```

取四个来源的并集，得到**完整已占用列表**。后续所有候选艺术家必须不在此列表中。

---

## 第 0.5 步：一次性分配所有艺术家，等待确认

根据项目主题方向（见 new-artist skill 第 1 步），自主搜索并提出 N 位候选艺术家，格式如下：

```
我计划并行创建以下 N 位艺术家，请确认无冲突后我再开始：

1. 艺术家 A — 理由：…… — 对应主题：……
2. 艺术家 B — 理由：…… — 对应主题：……
3. 艺术家 C — 理由：…… — 对应主题：……
...
```

**停下来等用户确认**，确认后再继续。收到确认前不创建任何文件或分支。

---

## 第 0.6 步：统一验证 upstream/main 基准

```bash
git diff --name-only upstream/main
git log upstream/main..HEAD --oneline
```

两条命令输出均必须为空，确认当前工作区干净后再继续。

---

## 第 1 步：并行创建各艺术家档案

为每位艺术家独立执行以下流程（可同时进行，互不影响）：

### 每位艺术家的独立流程

**① 新建独立分支（从 upstream/main 切出）**

```bash
git checkout -b submit/artist-{艺术家名小写英文}-jul2026 upstream/main
```

验证分支干净：
```bash
git diff --name-only upstream/main   # 必须为空
git log upstream/main..HEAD --oneline  # 必须为空
```

**② 读取模板**

按顺序读取：
- `主页/_模板/艺术家事实层.md`
- `灵感/艺术家案例/Hito Steyerl/Hito Steyerl.md`
- `.gitmessage`
- `CONTRIBUTING.md § Commit Message 规范`

**③ 创建三件套（A 类固定三个文件）**

```
灵感/艺术家案例/{艺术家名}/{艺术家名}.md      ← 主档案
灵感/艺术家案例/{艺术家名}/_assets/_SOURCES.md ← 来源清单
灵感/艺术家案例/{艺术家名}/谱系来源.md         ← 谱系来源
```

> ⚠️ 绝对不能创建 `视角分支/视角分支.md`，那是 C 类文件

**④ 文件内容检查清单**

- [ ] frontmatter 所有必填字段完整（name/nationality/born/medium/movements/key_works/significance）
- [ ] `contributors: ["@qingqiushen80-hub"]`（有引号，-hub 不能省）
- [ ] `significance` 含双引号时用单引号包裹整个值
- [ ] 谱系来源.md 有实质内容，无 `## 待补充` 占位符
- [ ] `_SOURCES.md` 上传者字段写明"本 PR 不归档图片，上传者：@qingqiushen80-hub"
- [ ] 无 `[[视角分支/]]` 死链
- [ ] 无 `[[../../概念词典/...]]` 等不存在的 wikilink
- [ ] 无 AI 生成标记
- [ ] 不含图片文件，不改动 `.gitignore`

**⑤ URL 实测验证（必须贴出结果）**

```bash
curl -s -o /dev/null -w "%{http_code} %{url_effective}\n" --max-time 10 {每条URL}
```

全部返回 200 才继续；404/429/000 必须换源再验证。

**⑥ BOM 检查**

```bash
grep -rl $'^\xef\xbb\xbf' 灵感/艺术家案例/{艺术家名}/
```

有输出则用 `sed -i 's/^\xef\xbb\xbf//' {文件}` 去除。

**⑦ Sync 检查**

```bash
git status
git diff --name-only upstream/main   # 必须只有本位艺术家的 3 个文件
git log upstream/main..HEAD --oneline  # 必须为空（还未 commit）
```

文件数超过 3 个立刻停下报告。

**⑧ Commit**

```bash
git add 灵感/艺术家案例/{艺术家名}/
git commit
```

Commit 标题格式：
```
A: 新增 {艺术家名} 事实层档案
```

- 顶格写，无前导空格
- 只有一个类型字母 `A`
- ≤ 72 字符，不以句号结尾
- 无 `feat:` 等英文前缀
- 无 `🤖 Generated with` / `Co-Authored-By: Claude` footer

Commit 正文三段：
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

**⑨ Push**

```bash
git push origin submit/artist-{艺术家名小写英文}-jul2026
```

**⑩ 回填 PR#（push 后立刻做，不得跳过）**

push 成功后确认 GitHub 生成的 PR 编号，立刻在主档和谱系来源.md 的贡献历史表中把 `待定` 改成真实编号，再补一个修复 commit 并 push。

**⑪ 同步 PR body**

确认 GitHub PR body 文件清单与真实 diff 一致（3 个文件），来源描述与实际文件一致，无过强验证声明。

---

## 第 2 步：汇总报告

所有艺术家完成后统一报告：

```
【批量创建汇总】
共创建：N 位艺术家

① {艺术家 A}
   分支：submit/artist-a-jul2026
   PR#：#XXX
   三件套：✅
   来源验证：✅ 全部 200

② {艺术家 B}
   分支：submit/artist-b-jul2026
   PR#：#XXX
   三件套：✅
   来源验证：✅ 全部 200

...

待处理问题：[如有，逐条列出]
```

---

## 绝对禁止事项

| 禁止操作 | 原因 |
|---------|------|
| 多位艺术家放在同一分支 / 同一 PR | 管理员无法按类型分别合入 |
| 从 `origin/main` 切出分支 | origin/main 领先 upstream/main，PR diff 会包含大量无关文件 |
| 创建 `视角分支/视角分支.md` | C 类文件，混入 A 类 PR 会被打回 |
| URL 不实测直接填写 | 可能提交 404 链接 |
| PR# 不回填 | 机械门禁，管理员会要求修复 |
| `git reset --hard` / `git push --force` / `git rebase` | 危险操作，可能丢失工作 |
| 新开 PR 代替原 PR 修复 | 直接在原分支 push，GitHub 自动更新 |
