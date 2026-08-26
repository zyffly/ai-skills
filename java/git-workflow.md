<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description Java 项目 Git 工作流：develop 强制、任务启动检查、PR 流程、版本号与规则接入
-->

# Java 项目 Git 工作流

## 适用范围

Java/Maven 项目的分支管理、提交、PR、发布与版本控制。

## 触发场景

- 开始开发/重构/优化任务
- 创建 PR、发布版本、规则接入
- 用户提及 Git 分支、develop、SNAPSHOT、版本 bump

## 与通用 Git 的关系

任务启动清单、日常提交、冲突处理等通用操作见 `skills/common/git-base.md`。本文补充 **Java 项目特有** 的分支策略、PR 流程与版本号规范。

---

## 一、提交信息格式

```
<type>(<scope>): <中文subject>
```

- `type`：英文固定枚举 — `feat` `fix` `refactor` `docs` `test` `chore` `style` `perf`
- `scope`：英文稳定模块名
- `subject`：中文动宾短句

示例：

```
feat(rbac): 新增管理员角色绑定接口
fix(oauth2): 修复 token 刷新时 scope 丢失
chore(rules): 接入 skills 规则引用
```

---

## 二、分支管理

| 分支 | 用途 |
|------|------|
| `main` / `master` | 生产主干，仅通过 release PR 合入 |
| `develop` | 开发主干，日常开发 PR 目标 |
| `feature/xxx` | 功能开发分支，从 develop 检出 |
| `refactor/xxx` | 重构分支 |
| `fix/xxx` | bug 修复分支 |
| `chore/xxx` | 治理/构建/依赖变更/规则更新 |
| `release/x.y.z` | 发布分支，合入 main |

### develop 分支强制要求

项目必须存在 `develop` 分支作为开发主干。若项目仅有 `main` 分支：

- **暂停所有操作**，先提示开发者创建 `develop` 分支并推送远程
- 建议设置 `develop` 分支保护
- **禁止**直接从 `main` 创建功能/治理分支

---

## 三、任务启动前置检查（强制执行）

**时机**：收到任何开发/重构/优化任务指令后，**在处理需求本身之前**立即执行。

| # | 检查项 | 操作 |
|---|--------|------|
| 1 | **当前分支** | `git branch --show-current`，确认当前所在分支 |
| 2 | **工作区干净** | `git status --short`，若有未提交改动，列出并暂停 |
| 3 | **同步开发主干** | `git fetch origin && git pull origin develop` |
| 4 | **创建任务分支** | 从 develop 创建功能分支（`feature/YYYYMMDD-feat-xxx` 或 `fix/YYYYMMDD-fix-xxx`） |

**约束**：

- 若当前已在其他功能分支，须先 stash/commit，切回 develop，再创建新任务分支
- 若 `git pull origin develop` 有冲突，先同步再继续
- 完成检查后，向用户声明：当前分支、是否基于最新主干、工作区是否干净

---

## 四、接入 skills 到项目

按项目类型分为三种场景。治理变更均通过 `chore/rules-bootstrap-YYYYMMDD` 或 `chore/rules-sync-YYYYMMDD` 分支，**经 PR 合入 develop**，禁止直接在 develop 提交。

### 4.1 新项目（无历史代码）

```
git init → 首次提交（空或 README）
  → 创建 develop 分支（main → develop）
  → 将 skills 引用写入项目规则入口（按所用 AI 工具的配置方式，如项目级规则文件或 AGENTS.md）
  → 切换治理分支（chore/rules-bootstrap-YYYYMMDD，从 develop 检出）
  → 提交规则引用与 .gitignore
  → 通过 PR 合并回 develop（强制）
  → 引导推送远程仓库
```

**关键步骤**：

1. `git init && git add README.md && git commit -m "chore: init repository"`
2. `git checkout -b develop`
3. 在项目规则入口中引用 `skills/` 下相关文档路径
4. `git checkout -b chore/rules-bootstrap-YYYYMMDD`
5. `git commit -m "chore(rules): 接入 skills 规则引用"`
6. 推送治理分支 → 创建 PR（`chore/rules-bootstrap-YYYYMMDD` → `develop`）
7. PR 合入后宣称「正式接入完成」

### 4.2 已有项目初次接入

**前置条件**（全部通过后再执行）：

1. 工作区干净：`git status --short` 无输出
2. 确认开发主干为 `develop`
3. 当前分支为 `develop`
4. `git fetch origin && git pull origin develop`
5. 确认无并发治理任务

**接入流程**：

```
确认前置条件
  → 切换治理分支（chore/rules-bootstrap-YYYYMMDD，从 develop 检出）
  → 写入/更新项目规则引用
  → 治理提交
  → 通过 PR 合并回 develop（强制）
```

### 4.3 已有项目增量更新

**前置条件**：

1. 当前任务已完成阶段性提交，工作区干净或已 stash
2. 不在高频业务开发中间、不在联调/发布前

**更新流程**：

```
确认前置条件
  → 切换治理分支（chore/rules-sync-YYYYMMDD，从 develop 检出）
  → 更新项目规则引用
  → 检查 diff，确认仅规则引用变更
  → 治理提交
  → 通过 PR 合并回 develop
```

**约束**：

- **规则更新不得与业务改动混合提交**
- 同步完成后，切回原任务分支，`git merge develop` 将最新规则带入
- 若任务分支有大量未整理改动，延期同步

---

## 五、关键节点分步提交

按实施计划执行时，在关键节点向用户建议提交：

- 设计方案确认后
- 核心功能实现完成
- 测试验证通过

不建议每改一个文件就提交。

---

## 六、PR 流程

### 日常开发 PR（feature → develop）

1. `git fetch origin && git merge origin/develop` 同步 develop
2. 本地构建 + 测试通过
3. 生成 PR 描述（含变更概述、测试结果、集成测试证据引用）
4. **设计合规审计**（强制）：逐项核对设计方案中的关键契约点：
   - 接口终态：全部端点已实现，权限标记一致
   - 配置终态：所有 config 字段已定义且命名一致
   - 流程终态：中间件链、鉴权链与设计一致
   - 权限矩阵：角色×操作的门控已生效
   - 核对结果写入 `CODE_REVIEW_AND_PR_DRAFT.md`；发现偏离即阻塞 PR
5. 创建 MR/PR

### 发布 PR（release → main）

1. 版本号确认（去掉 `-SNAPSHOT`）
2. 完整回归测试通过
3. CHANGELOG 更新
4. 创建 PR 并 @ 评审人

---

## 七、Java 项目版本号

- 开发阶段：`x.y.z-SNAPSHOT`
- 发布时：去掉 `-SNAPSHOT`，打 Git tag `vx.y.z`
- 版本号在父 POM `<revision>` 或 `<version>` 中统一管理

---

## 八、发布后回合与版本 Bump

发布 PR（release → main）合入并打 tag 后，须将 main 的发布提交回合同步至 develop，并 bump 到下一开发版本。

**流程**：

1. 确认 main 已合入发布 PR 且 tag 已打
2. 从 develop 切出 `chore/bump-x.y.z-SNAPSHOT` 分支
3. `git merge origin/main`，同步发布提交
4. 修改 `pom.xml` 中 `<version>` 为下一个开发版本（如 `1.8.0` → `1.9.0-SNAPSHOT`）
5. 提交：`chore: bump version to x.y.z-SNAPSHOT`
6. 创建 PR：`chore/bump-x.y.z-SNAPSHOT` → `develop`

**版本号规则**：默认按语义化版本 minor bump；特殊情况由人类指定。

---

## 九、合并策略

- 合并时仅使用 **Standard Merge（Create merge commit）**
- 禁用 Squash Merge（保持提交历史可追溯）
- 至少需要一位维护者审查通过

## 相关文档

- `skills/common/git-base.md` — Git 通用操作
- `skills/java/pr-and-review.md` — PR 描述与审查
- `skills/java/merge-pr.md` — 分支合并 PR 描述
