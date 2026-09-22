<!--
@author zyf
@version v1.1.0
@since 2026-08-24
@description 检查点写入时机、agent-state 最小字段、恢复流程与跨项目前置
-->

## 适用范围

本技能适用于 **跨会话、长任务、多步骤实施** 以及 **Agent 中断/切换** 时的状态持久化与恢复。定义：

- 任务状态文件 `agent-state.yaml` 的位置与 **最小字段**
- **何时写检查点**、极简路径下的最小检查点
- **恢复流程**（6 步）
- **跨项目** 任务须先读 `MULTI_PROJECT_PLAN`

---

## 触发场景

| 场景 | 动作 |
| ---- | ---- |
| 单次会话无法完成全部计划步骤 | 会话结束前写检查点 |
| 用户说「下次继续」「先到这里」 | 写 agent-state；**仅当** `实施记录.md` 已存在时才更新记录，不得为此创建记录 |
| 新会话启动且用户指向某任务目录 | 执行 §四 恢复流程 |
| 验证失败、阻塞、需人类输入 | 更新 blocked / escalation 字段 |
| 跨仓库/多项目任务 | 先读协调层 `MULTI_PROJECT_PLAN.md`，再读子项目 agent-state |
| 极简小改 | 可选最小检查点（见 §三） |

---

## 正文

### 一、状态文件位置

**路径：** `docs/tasks/<task>/agent-state.yaml`

- `<task>` 与任务目录名一致，如 `20260824-feat-user-auth`
- 与任务目录内 **已存在** 的设计/计划/记录 **同级**
- 不放在仓库根、不放在源码包内；避免与业务配置混淆

若任务尚未建目录，须先按 `git-base.md` 与 `doc-standards.md` 创建任务目录及 **当前阶段允许** 的文件，再创建 agent-state。**不得** 为此补建 `实施计划.md`、`实施记录.md`。`plan_doc` / `record_doc` 在文件不存在时可省略或为 `null`，禁止指向尚未创建的路径。

### 二、最小字段 YAML 示例

以下为核心字段；可按任务扩展。`design_doc` 在设计文档已存在时填写。**`plan_doc` / `record_doc` 为可选**：文件不存在时省略或写 `null`，禁止指向尚未创建的路径，也不得为填 yaml 而创建这两类文件。

设计阶段示例：

```yaml
phase: design
design_doc: docs/tasks/20260824-feat-user-auth/详细设计方案.md
plan_doc: null
record_doc: null
```

实施中示例（计划与记录均已存在）：

```yaml
# agent-state.yaml — 任务执行状态（机器可读 + 人类可读摘要）
task_id: 20260824-feat-user-auth
updated_at: "2026-08-24T14:30:00+08:00"

# 当前所处协作阶段：design | plan | execute | verify | done | blocked
phase: execute

# 关联文档（相对仓库根或任务目录，团队统一一种写法）
design_doc: docs/tasks/20260824-feat-user-auth/详细设计方案.md
plan_doc: docs/tasks/20260824-feat-user-auth/实施计划.md
record_doc: docs/tasks/20260824-feat-user-auth/实施记录.md

# 计划进度：最后完成的步骤号（0 表示尚未完成任何步）
last_completed_step: 2
next_step: 3
next_step_title: "实现 CancelOrderService 及单元测试"

# 分支与工作区
git_branch: feat/user-auth-cancel
working_tree_summary: "步骤 2 已提交；步骤 3 工作区有 WIP 未提交"

# 阻塞与升级（无阻塞时 blocked: false）
blocked: false
blocked_reason: ""
escalation: none  # none | human_required | design_rework | scope_change

# 最近一次验证/失败摘要（便于恢复时优先处理）
last_verification:
  step: 2
  result: passed
  command: "mvn -pl order-service test -Dtest=CancelReasonRepositoryTest"
last_failure: null

# 会话交接摘要（3～8 行，写给下一任 Agent/人类）
handoff_note: |
  设计已定稿 v1.1；计划已确认。步骤 1～2 完成并通过验证。
  步骤 3 需新建 CancelOrderService，设计锚点见设计 §5.2。
  注意：退款接口 Mock 尚未配置，见 blocked 若置 true。

# 跨项目（单项目任务可省略或留空）
multi_project: false
coordination_doc: ""
```

**扩展字段（可选）：** `open_questions`、`evidence_paths`、`related_prs`、`test_profile`

### 三、何时写检查点

| 时机 | 必填更新 | 说明 |
| ---- | -------- | ---- |
| 设计定稿后 | phase=plan | 便于下一会话直接进入写计划 |
| 计划确认后 | phase=execute, next_step=1 | 实施起点 |
| **每完成一步且验证通过** | last_completed_step, last_verification | 推荐习惯 |
| **会话结束前** | handoff_note, updated_at, working_tree_summary | **强制** |
| 验证失败 | blocked=true, last_failure, escalation | 配合 verification.md |
| 任务整体完成 | phase=done, last_completed_step=末步 | 收尾后仍保留供审计 |

**极简路径最小检查点**（`minimal-change.md`）：

- 至少更新：`updated_at`、`handoff_note`（改了什么、验了什么、结论）
- 若存在 agent-state，设 `phase: execute` 或 `done`，`last_completed_step: 1`

### 四、恢复流程（6 步）

新会话接手任务时， **按序执行**，不得跳过：

| 步 | 动作 | 产出 |
| -- | ---- | ---- |
| 1 | **定位任务** | 确认 `docs/tasks/<task>/` 存在；读取 agent-state.yaml |
| 2 | **读协调层**（若 multi_project=true） | 先读 `MULTI_PROJECT_PLAN.md`（见 `cross-project.md`），再读子项目状态 |
| 3 | **读已存在的任务文档** | 设计定稿状态；若计划/记录已存在则读其确认状态与最近条目。设计未确认却已有计划/记录 → 按 `collaboration.md` 任务文档阶段门控询问人类，未得到处理方式前不继续计划或实施 |
| 4 | **对齐 Git** | `git status` / 切换 `git_branch`；处理 WIP 与 handoff 描述一致 |
| 5 | **确定续跑点** | 从 `next_step` 开始；若 blocked，先解阻塞或请求人类 |
| 6 | **向用户确认** | 用 3～5 句复述进度与下一步，获明示后继续 |

恢复后 **首条实施动作** 须是：执行或补做上一步的验证（若 last_verification 为 failed 或缺失）。

### 五、与验证、计划的关系

```text
实施 → 验证 → 更新实施记录 → 更新 agent-state → （会话结束）
          ↑ fail                          │
          └──────── blocked ──────────────┘
```

- 失败处理细节：`verification.md` §四
- 计划步骤编号须与 agent-state 的 step 字段 **一致**
- 不得在未读 agent-state 的情况下假设「从零开始」

### 六、跨项目任务

当 `multi_project: true` 或任务目录在协调仓库中时：

1. **第一读** `MULTI_PROJECT_PLAN.md`（路径见协调仓库 `docs/` 或 `cross-project.md` 约定）
2. 确认 **当前子项目** 在计划中的序号与前置依赖是否已满足
3. 再读 **本子项目** `agent-state.yaml` 与 **已存在** 的任务文档
4. handoff 时须同步更新 **协调层** 计划中的状态列（若协调文档有要求）

单项目任务 **禁止** 误读其他项目的 agent-state 作为续跑依据。

### 七、禁止事项

- 不得在 agent-state 中存放密钥、Token、密码
- 不得用 agent-state **替代** 实施记录中的验证证据
- 不得省略 handoff_note「因为下次我还记得」— 会话不继承未持久化的上下文
- 状态文件与已存在任务文档 **版本不一致** 时（如计划已改但 state 未更新），以 **文档为准** 并立即修正 yaml

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `plan-and-execute.md` | 步骤编号与实施记录 |
| `verification.md` | last_verification / last_failure |
| `minimal-change.md` | 最小检查点 |
| `cross-project.md` | MULTI_PROJECT_PLAN 结构与协调层 |
| `doc-standards.md` | 任务目录与三件套 |
| `agent-state.md` | 阻塞/升级语义扩展（若已建立） |
| `scenario-routing.md` | 「继续任务」场景路由 |
