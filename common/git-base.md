<!--
@author zyf
@version v1.2.0
@since 2026-08-24
@description Git 基础：任务启动检查、提交格式、分步暂存提交、风险禁区与每次 commit/push 门禁
-->

# Git 基础

## 适用范围

本技能适用于 **所有涉及 Git 的代理操作**：任务启动、日常提交、暂存范围核对、冲突上报与 **风险禁区**。Java 项目分支策略（develop、发布 PR）见 `java/git-workflow.md`。

**不包含：** 规则仓库 sync/bootstrap、治理链升级、manifest 同步等流程机器。

---

## 触发场景

| 场景 | 动作 |
| ---- | ---- |
| 开发/重构/优化任务开始 | 执行 §一 任务启动检查 |
| 准备 `git commit` / `git push` | 先过 §六（含 `collaboration.md` 提交/推送确认，取并集）；通过后再走 §三 §四 |
| 用户未明示本次 commit / push | **不得** 执行该命令 |
| 合并、变基前 | 核对 §五 风险禁区 |
| 切换项目/会话前 | 已获确认的 commit，或 stash（见 `cross-project.md` §七）；禁止为切项目自行 commit |

---

## 正文

### 一、任务启动检查

任务涉及写代码或长期分支工作时， **开始前** 完成：

1. **确认仓库根**：`git rev-parse --show-toplevel`；多仓库场景确认 **当前操作目标**（见 `workspace-boundary.md`）
2. **当前分支与远程**：`git status -sb`、`git branch -vv`；报告当前分支及与 `origin` 的关系
3. **工作区干净**：若有未提交或未跟踪变更， **列出并暂停**；待用户决定 stash、提交、纳入本任务或排除后再继续
4. **分支策略**：按项目约定确认基于哪条主干（如 `develop`）；新工作须从 **最新主干** 创建 feature/fix 分支，或确认已在正确分支
5. **任务目录**：标准任务创建 `docs/tasks/YYYYMMDD-feat-xxx/`，按阶段放入已允许的文件（见 `doc-standards.md`）；**不得** 在设计确认前初始化 `实施计划.md`、`实施记录.md`

**任务启动清单：**

- [ ] 已确认当前仓库与分支
- [ ] 工作区状态已处理或已获用户确认
- [ ] 分支基于正确主干（或用户明示例外）
- [ ] 任务目录已创建（标准流程）

**说明：** 本技能 **不要求** 自动 `git pull` / `fetch` 同步；若项目要求开工前同步，按 `java/git-workflow.md` 或用户当轮指令执行。

### 二、提交信息规范

采用 **Conventional Commits**：`类型(可选范围): 描述`

**类型常用：** `feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`

**规则：**

- 标题 **祈使语气**，说明「做了什么」而非仅文件列表
- 一事一提；避免无关变更混在同一提交
- 复杂变更空行后写正文（动机、要点、验证）
- 页脚可选：`Refs #123`、`Closes #456`、`BREAKING CHANGE: ...`
- 仓库另有 `CONTRIBUTING`、commitlint 时 **从其规定**

**模板：**

```text
<类型>(<可选范围>): <简短描述>

- <可选正文>

<可选页脚>
```

### 三、提交前自检

- `git diff` / `git diff --staged` 核对暂存范围与意图一致
- 无密钥、Token、真实内网地址、无意义的本地绝对路径
- 无仅换行符变化的噪声 diff（见 `collaboration.md` §3.4）
- 提交信息符合 §二

### 四、分步暂存提交（Staged Commits）

大任务或多文件改动时，按 **逻辑块** 拆分提交，便于审查与回滚：

| 原则 | 说明 |
| ---- | ---- |
| **一步一提交（可选）** | `plan-and-execute.md` 中独立验证的步骤，验证通过后 **可建议** 单独 commit；验证通过只构成建议，不构成授权 |
| **语义聚合** | 同一功能的多文件改动一提交；文档与对应代码 **同提交** |
| **禁止混杂** | 不得在同一提交中混合：无关 feature + 格式化全库；治理/规则同步 + 业务功能 |
| **部分暂存** | 使用 `git add -p` 或按路径暂存，确保 `git diff --staged` 可读 |

**推荐顺序：** 契约/文档（若先定稿）→ 实现 → 测试 →  chore（仅当与功能提交分离更清晰时）

### 五、风险与禁区

**禁止（除非用户在本对话中明确要求）：**

- `git push --force` / `--force-with-lease`， **尤其** `main`、`master`、`develop` 等共享分支
- `git reset --hard` 在未确认影响范围时
- `git commit --no-verify`、`--no-gpg-sign` 等跳过 hook
- 提交生成物、IDE 私有配置、大二进制（除非项目明确要求）
- **擅自** `commit` / `push`（未获当轮人类明示时；见 §六）

**谨慎：**

- 合并/变基前 `git fetch`；冲突时 **列出文件、暂停**，按项目流程解决
- 子模块/多仓库：写操作前再次确认 **目标仓库路径**

### 六、Git 门禁 checklist（每次 commit / push 前）

本清单与 `collaboration.md`「提交/推送确认」同向适用，**取并集**；只过一篇不算过。不含 sync/bootstrap。写盘本身不要求过本清单。

- [ ] **分支正确**：当前在 feature/fix 或用户授权分支，非误在主干直接开发
- [ ] **工作区可解释**：未提交变更属于本任务；无关改动已 stash 或还原
- [ ] **无混杂提交意图**：暂存区未混合 **治理/规则库变更** 与 **业务功能**（跨库时各自仓库分开）
- [ ] **无冲突标记**：不存在未解决的 merge/rebase 冲突
- [ ] **敏感信息**：diff 中无密钥与私密配置
- [ ] **commit / push 须人类确认**（复述 `collaboration.md` 权威句）：任何 `git commit`、`git push` 均须当轮人类明示同意后才能执行。「建议提交」、计划确认、验证通过、只说「继续」均不构成授权。确认本次 commit ≠ 确认 push。未确认则只改工作区。本条与 `git-base.md` 门禁同向适用，取并集，不得只执行其中一篇。

未勾选人类确认时：列出暂存范围与拟写的 commit message 或 push 目标，**停手询问**；不得在对话里静默勾完再执行。

任一项不通过：**停止 commit/push**，向用户说明阻塞项。

### 七、常用命令速查

| 目的 | 命令 |
| ---- | ---- |
| 简短状态 | `git status -sb` |
| 未推送提交 | `git log origin/<branch>..HEAD --oneline` |
| 抓取远程 | `git fetch --all --prune` |
| 暂存工作 | `git stash push -m "说明"` |
| 单文件还原 | `git restore <path>` |

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `collaboration.md` | 提交/推送确认（权威句，与本文件门禁取并集） |
| `java/git-workflow.md` | develop 分支、发布 PR、规则初始化 |
| `plan-and-execute.md` | 分步提交与计划步骤 |
| `cross-project.md` | 切换项目前 Git 状态 |
| `workspace-boundary.md` | 多仓库目标确认 |
