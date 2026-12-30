<!--
@author zyf
@version v1.5.1
@since 2026-08-24
@description 场景路由表：任务类型 → 应读 skills 文档与关键门控
-->

# 场景路由

## 适用范围

本文件将常见任务 **场景** 映射到应读的 skills 文档与 **关键门控**，供 Agent 与人类在任务开始时快速定位流程。不替代各文档正文；进入场景后须 **完整阅读** 所列文档的相关章节。

## 触发场景

- 新对话开始、用户描述任务意图但尚未指明具体流程时。
- 不确定当前应处于执行环哪一阶段，或应读哪篇文档时。
- 任务类型跨越多个域（如 Java 开发 + 集成测试 + PR）需组合阅读时。
- 从阻塞/恢复/跨项目切换回主线时，确认应回到哪条流程。

---

## 场景对照表

**使用方式：** 从上到下匹配 **触发条件**；读取 **应读文档** 列全部条目（同一行内按从左到右顺序）；遵守 **关键门控** 后方可推进。

| 场景 | 触发条件 | 应读文档 | 关键门控 |
| ---- | -------- | -------- | -------- |
| **总则与模式判定** | 任意任务首轮；动词/范围不清 | `collaboration.md` | 先判定只读/手术刀/扩展/重构；范围不清先确认 |
| **场景路由** | 不知读哪篇文档 | `scenario-routing.md`（本文） | 匹配场景后再深入域文档 |
| **Agent 状态判定** | 需确认当前处于哪一协作态 | `agent-state.md` | 状态与执行环阶段对齐后再动作 |
| **工作区识别** | 打开多仓库目录；路径含参考项目名 | `workspace-boundary.md` | 先识别当前项目再写盘 |
| **开发任务启动** | 新功能/缺陷/优化；尚无设计 | `collaboration.md` → `doc-standards.md` → `git-base.md` | 创建任务目录（按阶段放文件）；不得开工齐套；Git 前置检查通过（开工一次，不含 commit 确认） |
| **Git 前置检查** | 开发/重构/优化任务开始；设计阶段开始前；切到新任务或新仓库时 | `git-base.md` §一（Java 再读 `java/git-workflow.md` §三） | 仓库根、分支、工作区、任务目录。开工做一次。**不含** commit/push 确认。写盘不重复走本行 |
| **提交/推送确认** | 准备执行 `git commit` 或 `git push` | `collaboration.md` 提交/推送确认 → `git-base.md` §六 | 当轮人类明示；commit 与 push 分开确认；与总则并集。未确认不得执行该命令 |
| **极简路径** | 单行/单文件小改；范围明确；低风险 | `minimal-change.md` → `collaboration.md` | 满足进入条件；不满足则升级标准流程 |
| **极简路径升级** | 极简实施中发现范围/风险超预期 | `minimal-change.md` → `design.md` | 停止压缩流程；从补设计开始，禁止一次补齐三件套 |
| **设计阶段** | 标准流程；方案未定；需终态视图 | `design.md` → `doc-standards.md` | **设计确认**前不得写代码，亦不得创建计划/记录 |
| **设计已确认** | 人类已批准设计方案 | `plan-and-execute.md` | **同时** 创建实施计划与实施记录，不得偏离已确认范围 |
| **计划编制** | 设计已通过；将拆解实施步骤 | `plan-and-execute.md` → `verification.md` | 每步须有验证方式与验收标准 |
| **计划已确认** | 人类已批准实施计划 | `plan-and-execute.md` → `collaboration.md` | **计划确认**后开始实施 |
| **逐步实施** | 执行计划中当前步骤 | `plan-and-execute.md` → `collaboration.md` | 遵守操作模式；一步一验 |
| **单步验证** | 完成计划中的单步改动 | `verification.md` | 失败即停；不得堆步跳过验证 |
| **验证失败** | 测试/构建/手工验证不通过 | `verification.md` → `agent-state.md` | 回退修复或阻塞；不得标记完成 |
| **检查点写入** | 阶段完成；会话结束前 | `checkpoint-and-recovery.md` → `doc-standards.md` | 更新 **已存在** 的任务文档状态与未完成项；不得为此补建计划/记录 |
| **跨会话恢复** | 新会话继续未完成任务 | `checkpoint-and-recovery.md` → `agent-state.md` | 先读检查点/任务文档再动作 |
| **阻塞（依赖/环境）** | 缺插件/依赖/权限/工具 | `agent-state.md` → `collaboration.md` §3.5 | 停手上报；**依赖补齐确认**后继续 |
| **阻塞（设计/范围偏差）** | 实施与已确认设计不符；需扩大范围 | `agent-state.md` → `design.md` | **范围扩大确认**或回退设计 |
| **阻塞（跨项目）** | 需写非当前工作区仓库 | `agent-state.md` → `cross-project.md` → `workspace-boundary.md` | **跨项目升级确认**；只读参考项目不得写 |
| **跨项目协调** | 多仓库同一需求；需统一方案 | `cross-project.md` → `design.md` | 协调层方案确认后再分项目计划 |
| **跨项目 handoff** | 切换至另一项目实施 | `cross-project.md` → `checkpoint-and-recovery.md` | 双层状态：协调 + 项目检查点 |
| **Java 编码** | 写/改 Java/Spring 业务代码 | `java/coding-standards.md` → `collaboration.md` | JPA/MapStruct 约定优先（见 coding-standards） |
| **Java Git 工作流** | 分支/commit/PR 流程 | `java/git-workflow.md` → `git-base.md` | develop 分支策略；commit 格式；日常提交与 git-base / 总则并集 |
| **PR 创建** | 功能完成待合入 | `java/git-workflow.md` → `java/pr-and-review.md` | PR 描述完整；用户要求时才 push；不得顺手 commit |
| **代码审查** | 用户要求 review；或只读评审 | `java/pr-and-review.md` → `collaboration.md` | 默认只读；`[建议优化]` 不擅自改 |
| **分支合并发布** | 发布/合并 PR 描述 | `java/merge-pr.md` → `java/git-workflow.md` | 合并说明与变更范围准确 |
| **项目约定** | Swagger 示例、PR 落盘等 | `java/project-conventions.md` | 与目标仓库已有约定一致 |
| **集成测试** | 测试方案/环境/场景/执行 | `java/integration-test.md` → `verification.md` | 阶段机顺序；门禁未过不进入下一阶段 |
| **集成测试快路径** | 单接口小改；环境就绪；范围明确 | `java/integration-test.md` → `minimal-change.md` | 不满足则走完整测试阶段机 |
| **Android 单测** | 编写/评审 Android 单测；单测过慢或超时；验证命令含 UnitTest | `android/unit-test.md` → `android/doc-and-dev.md` §八 → `common/verification.md` | 不改生产流程迁就测试；测试线程不空等；`UP-TO-DATE` 不算重跑；先按限定范围跑 |
| **Android 开发** | Android 客户端任务 | `android/doc-and-dev.md` → `design.md` | 四层文档体系；Compose/UI 约定；构建前按 `doc-and-dev.md` §八静态查 JDK（不得试跑反推） |
| **文档编写/更新** | 任务文档、设计/计划/记录 | `doc-standards.md` | 按阶段创建或更新已允许的文件；文件头、目录结构、状态字段 |
| **任务收尾** | 功能验证通过；准备交付 | `checkpoint-and-recovery.md` → `doc-standards.md` | 已存在的任务文档状态置完成；不得为收尾补建计划/记录 |
| **委派/续跑** | 长任务拆分；会话交接 | `java/delegation-prompts.md` → `checkpoint-and-recovery.md` | 续跑 prompt 须含检查点与应读文档 |

---

## 路由决策流程

```text
用户意图
    │
    ├─ 只读/审查？ ──→ collaboration §只读 + pr-and-review
    │
    ├─ 工作区不明？ ──→ workspace-boundary
    │
    ├─ 跨仓库？ ──→ cross-project + workspace-boundary
    │
    ├─ 极简条件满足？ ──→ minimal-change
    │       └─ 否 ──→ design → plan-and-execute → 实施
    │
    ├─ 测试相关？
    │       ├─ Android 单测 / Robolectric / UnitTest？ ──→ android/unit-test
    │       └─ Java 集成测试？ ──→ java/integration-test
    │
    └─ 阻塞/恢复？ ──→ agent-state → checkpoint-and-recovery
```

---

## 组合阅读原则

1. **common 先行：** 未读 `collaboration.md` 不得跳过语义模式与门控。
2. **一行全读：** 表格同一行内文档 **并列必读**，不得只读第一篇。
3. **域文档后置：** 确定 common 流程后再进入 `java/` 或 `android/`。
4. **升级回表：** 极简/快路径不满足条件时，回到本表「设计阶段」或「计划编制」行重新路由。
5. **状态同步：** 切换场景时更新 `agent-state.md` 对应态，并在任务检查点记录。

---

## 刻意不纳入本库的场景

下列场景在团队治理流程中可能存在，**skills 库不提供独立流程**；若遇类似需求，仅执行最小必要动作：

| 原团队场景 | 本库处理 |
| ---------- | ---------- |
| 规则仓库 sync / bootstrap | 不实施；仅 `git-base.md` **Git 前置检查** |
| 治理版本升级 | 不实施；手动更新 skills 文档 |
| 技能改进 capture/refresh | 不实施；**任务目录记录流程问题** |

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `collaboration.md` | 总则、执行环、人机门控 |
| `agent-state.md` | 六态与阻塞恢复 |
| `workspace-boundary.md` | 工作区与参考项目 |
| `minimal-change.md` | 极简路径判定 |
| `design.md` | 设计阶段 |
| `plan-and-execute.md` | 计划与实施 |
| `verification.md` | 验证闭环 |
| `checkpoint-and-recovery.md` | 检查点与恢复 |
| `cross-project.md` | 跨项目协作 |
| `doc-standards.md` | 任务文档规范 |
| `git-base.md` | §一 Git 前置（开工一次）；§六 提交门禁，与总则提交/推送确认取并集 |
