<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description 文档规范：任务三件套、文件头、函数注释、模块文档结构与 docs 组织
-->

# 文档规范

## 适用范围

本技能规定 **任务驱动文档**、**Markdown/源码文件头**、**函数级注释** 与 **项目 docs 目录** 的组织方式。适用于 Java、Android 及 common 域下所有开发任务。

设计阶段结构见 `design.md`；计划与实施记录同步见 `plan-and-execute.md`。

---

## 触发场景

| 场景 | 动作 |
| ---- | ---- |
| 新建开发/重构任务 | 创建任务目录与三件套 |
| 新建或大幅修改 `.md` / 源码文件 | 补全文件头 |
| 新增 public 方法、Service 接口、ViewModel API | 按语言规范写函数注释 |
| 整理模块说明、API 契约 | 按模块文档结构更新 `docs/` |
| PR 提交前 | 核对任务文档与代码文档是否同步 |

---

## 正文

### 一、任务目录三件套

**路径：** `docs/tasks/YYYYMMDD-feat-xxx/`

| 文件 | 用途 | 状态字段 |
| ---- | ---- | -------- |
| `详细设计方案.md` | 终态视图、方案、评审定稿 | 草案 / 评审中 / 已定稿 |
| `实施计划.md` | 可执行步骤、验证方式、验收标准 | 草案 / 已确认 / 执行中 / 已完成 |
| `实施记录.md` | 过程日志、问题、验证证据、偏差 | 进行中 / 已完成 |

**命名：** `YYYYMMDD` 为任务启动日（8 位）；`feat-xxx` 为英文 slug（如 `feat-user-auth`）。

**要求：**

- 三件套 **同目录共存**；极简任务可省略独立设计/计划，但须在 `实施记录.md` 说明理由（见 `minimal-change.md`）
- **定稿设计、确认计划** 须在编码前完成；**实施记录** 随步骤更新，不得事后补造
- PR 合并前：任务文档状态与代码一致；**合并后不再修改** 已定稿的三件套（除非新开修复任务目录）
- Android 项目可用 `设计方案.md` 代 `详细设计方案.md`，语义等同（见 `android/doc-and-dev.md`）

**可选辅助文件：** `agent-state.yaml`（跨会话状态，见 `checkpoint-and-recovery.md`）；`docs/local/` 下草稿 **不入库**（项目 `.gitignore` 须忽略 `docs/local/`）。

### 二、Markdown 文件头

所有 **skills 文档**、**任务目录文档**、**docs 下长期维护文档** 须在文首使用 HTML 注释头：

```markdown
<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description 一句话说明本文档职责
-->
```

| 字段 | 规则 |
| ---- | ---- |
| `@author` | 作者标识 |
| `@version` | 语义化版本，重大修订递增 |
| `@since` | 创建日期 YYYY-MM-DD |
| `@description` | 50 字以内，说明「写什么、给谁用」 |

**修订记录：** 长期文档在正文「0. 文档说明」或「修订记录」表中维护版本历史；任务三件套可在 `详细设计方案.md` §0.1 记录。

### 三、源码文件头

**Java：** 类/接口文件使用 JavaDoc 文件头（与模块文档一致时 `@author` 等与团队约定对齐）：

```java
/**
 * 订单取消领域服务。
 *
 * @author zyf
 * @version 1.0.0
 * @since 2026-08-24
 */
```

**Kotlin（Android）：** 公开类型使用 KDoc，字段含义与 `ViewState` / `UserIntent` 须写清业务语义。

### 四、函数与方法注释

| 语言 | 必须注释 | 内容要求 |
| ---- | -------- | -------- |
| **Java** public / protected 方法 | 是 | `@param`、`@return`、`@throws`；非显而易见逻辑加一句业务说明 |
| **Java** Service 接口方法 | 是 | 契约级说明；行为变更须同步 `docs/` 契约文档 |
| **Kotlin** public ViewModel/API | 是 | 参数、返回值、线程/副作用；Compose 组件说明 Preview 对应状态 |

**禁止：** 注释与实现矛盾；仅重复方法名的无信息注释；删除既有有效 JavaDoc/KDoc（手术刀模式见 `collaboration.md`）。

### 五、模块文档结构（docs/）

推荐 **稳定契约在上、任务归档在下**：

```text
docs/
├── standards/           # CONTRIBUTING、PR 自检等
├── 1_*.md               # 架构/领域/数据库等契约（按项目编号）
├── ADR/                 # 架构决策记录（可选）
├── local/               # 本地草稿（gitignore）
└── tasks/               # 任务三件套（按 YYYYMMDD-feat-xxx）
```

**原则（与 code-and-docs 精神一致）：**

1. **代码变、文档跟**：Entity/DTO/API/配置变更须在 **同一 PR** 内更新对应 `docs/` 契约
2. **单一真相源**：表结构、路由、领域模型以 designated `docs/*.md` 为准，不在多处重复定义
3. **任务与契约分离**：`docs/tasks/` 存过程；编号契约文档存 **终态知识**
4. **链接而非复制**：任务文档引用契约 § 节号，避免大段粘贴导致漂移

### 六、PR 与审查文档落盘

| 文档 | 路径 | 说明 |
| ---- | ---- | ---- |
| 代码审查 + PR 草稿 | `docs/local/CODE_REVIEW_AND_PR_DRAFT.md` | 见 `java/pr-and-review.md` |
| 分支合并描述 | `docs/local/PR_MERGE_DESCRIPTION.md` | 见 `java/merge-pr.md` |
| 任务内 PR 描述 | 任务目录 `PR_DESCRIPTION.md` | 见 `java/project-conventions.md` |

`docs/local/` 为本地工作区；是否提交由项目约定决定，默认 **不提交** 含敏感草稿的路径。

### 七、自检 checklist

提交或 PR 前：

- [ ] 任务三件套路径、命名符合 §一
- [ ] 新建/大改文档含 §二 文件头
- [ ] public API 注释完整且与实现一致
- [ ] 契约类变更已更新对应 `docs/*.md`
- [ ] 无将 `docs/local/` 误提交（若项目已 ignore）

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `design.md` | 详细设计方案结构与模板 |
| `plan-and-execute.md` | 实施计划与实施记录字段 |
| `collaboration.md` | 输出完整性与文档锁死 |
| `java/project-conventions.md` | Java PR 输出路径 |
| `android/doc-and-dev.md` | Android 四层文档与 tasks 命名 |
