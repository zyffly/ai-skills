<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description 任务委派与续跑：自包含 prompt 结构，无对话历史依赖
-->

# 委派与续跑提示

## 适用范围

长任务拆分、多会话续跑、子任务并行、审查/测试/实现委派。适用于 **任何** AI 工具；委派方须假设 **受托方没有当前对话历史**。

## 触发场景

- 主会话将实现、审查、集成测试交给另一轮对话或另一 Agent。
- 用户说「继续任务 xxx」「在新会话里做 yyy」。
- 跨项目 handoff 后另一会话接手（配合 `common/checkpoint-and-recovery.md`）。

---

## 一、核心原则

1. **自包含**：prompt 须含目标、范围、规则引用、输入/输出、验证方式、排除项。
2. **规则引用 skills 路径**：写 `须遵循 skills/java/coding-standards.md §x`，不写工具专有配置文件名。
3. **检查点先行**：续跑 prompt 须含任务目录、当前 phase、未完成项、应读文档列表。
4. **返回后集成**：受托方完成后，主会话须验证产出；仅当 `实施记录.md` **已存在** 时更新记录，继续下一步（见 §九）。设计未确认不得为此创建记录。

---

## 二、新任务开始（最小触发）

```text
开始新任务：<一句话目标>

背景：<为什么做>
范围：<改什么，不改什么>
限制：<技术约束>
关联项目：<路径，如有>
应读 skills：<如 common/design.md, java/coding-standards.md>
```

**示例：**

```text
开始新任务：auth-server 新增操作日志查询接口

背景：审计合规
范围：新增表 + GET /api/v1/admin/operation-logs；不改用户侧日志
限制：沿用现有统一响应格式
应读 skills：common/design.md, java/coding-standards.md, java/git-workflow.md
```

**行为链：** 读 `common/scenario-routing.md` → 判定是否设计 → 如需则 `design.md` → 设计确认 → 计划 → 实施 → 验证

---

## 三、继续已有任务

```text
继续任务：<任务目录路径，如 docs/tasks/20260824-feat-xxx>

当前状态：<摘自任务状态或实施记录：phase、已完成步骤、阻塞项>
应读 skills：<列表>
下一步：<唯一明确的下一动作>
```

**示例：**

```text
继续任务：docs/tasks/20260824-feat-rbac-admin

当前状态：实施计划步骤 3/5 完成；步骤 4 验证失败（403）
应读 skills：common/checkpoint-and-recovery.md, common/verification.md, java/integration-test.md
下一步：修复权限配置并重跑步骤 4 全部验证
```

**行为链：** 读检查点 → 恢复 agent 状态 → 声明阶段 → 继续执行

---

## 四、跨项目任务

```text
跨项目任务：<一句话描述>

涉及项目：
- <项目A>（角色：依赖方/主项目）
- <项目B>（角色：主项目/依赖方）

请先读 common/cross-project.md，产出协调文档并确认边界后再分项目实施。
```

---

## 五、集成测试

```text
为 <feature/任务目录> 准备集成测试

测试范围：<API 或模块>
planProfile：<default / rbac-admin / ...>
scope：<PR-MIN / A1-A2 / ...>
runtimeMode：local
PR 门禁：是 / 否

须遵循 skills/java/integration-test.md 阶段机；先检查门禁再 exec。
```

---

## 六、PR 审查（只读）

```text
审查 <分支名> 相对于 develop 的变更

模式：只读（见 common/collaboration.md）
须遵循 skills/java/pr-and-review.md 审查清单
聚焦：<安全 / 性能 / 规范>
输出：审查报告 + [建议优化] 列表；不擅自改代码
```

---

## 七、委派类 prompt 模板

### 实现类

```text
在当前项目中实现：<具体任务>

规则：
- skills/java/coding-standards.md（构造器注入、DTO、JPA 约定）
- skills/java/git-workflow.md（commit 格式）
- skills/common/verification.md（完成后验证）

输入文件：<路径>
输出要求：<交付物>
验证方式：<mvn test / curl / ...>
不在此范围：<明确排除>
```

### 审查类

```text
审查 <分支> 相对 develop 的差异

规则：skills/java/coding-standards.md §审查速查 + skills/java/pr-and-review.md
输出：审查报告路径 + 问题列表（严重级别）
```

### 集成测试类

```text
为 <feature> 编写/执行集成测试

规则：skills/java/integration-test.md §一～§八
profile：<name>
scope：<范围>
环境：docs/tests/ENVIRONMENT_<profile>.md
输出：SCENARIO + tc_*.sh + test_run 或更新测试状态
```

---

## 八、规则引用速查

| 子任务类型 | 应引用 skills |
| ---------- | ------------- |
| Java 编码 | `java/coding-standards.md` |
| 设计方案 | `common/design.md` |
| Git 操作 | `common/git-base.md`、`java/git-workflow.md` |
| 集成测试 | `java/integration-test.md` |
| 跨项目 | `common/cross-project.md`、`common/workspace-boundary.md` |
| 验证 | `common/verification.md` |
| Android | `android/doc-and-dev.md` |

---

## 九、受托方返回后主会话动作

1. **验证**：对照 skills 与任务验收标准检查产出
2. **集成**：合并到主任务上下文（代码/文档/测试状态）
3. **记录**：仅当 `实施记录.md` **已存在** 时更新，注明委派完成部分与时间；设计未确认不得为此创建记录
4. **继续**：基于结果执行计划下一步；若失败则 `agent-state.md` 阻塞

---

## 十、不适合委派的任务

- **跨项目协调**（需全局视角与 MULTI_PROJECT_PLAN）
- **设计方案定稿**（需人类决策）
- **数据库 schema 结构性变更**（高风险，宜主会话全程监督）
- **多模块强联动修改**（拆分后易丢上下文，除非每段 prompt 极完整且检查点严密）

---

## 十一、使用建议

- 以上为 **最小触发结构**；复杂任务多写背景与边界，减少确认往返
- 关键词到位即可，不必背诵全文模板
- 续跑时 **检查点质量** 决定续跑成功率；见 `common/checkpoint-and-recovery.md`

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `common/scenario-routing.md` | 场景→文档路由 |
| `common/checkpoint-and-recovery.md` | 检查点字段与恢复 |
| `common/agent-state.md` | 阻塞与升级 |
| `common/cross-project.md` | 跨项目 handoff |
