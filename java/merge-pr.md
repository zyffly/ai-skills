<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description 分支合并 PR 描述：feature→develop、release→main 模板与生成流程
-->

# 分支合并 PR 描述

## 适用范围

本技能用于生成分支 **合并到目标主干** 时的 PR 描述文档（非单次功能开发的 feature PR，后者见 `pr-and-review.md`）。

典型场景：

- **功能合并**：`feature/*` → `develop`
- **发布合并**：`release/*` 或 `develop` → `main`（生产主干）

---

## 触发场景

| 场景 | 动作 |
| ---- | ---- |
| 功能分支开发完成，合并入 develop | 生成 feature→develop 合并 PR 描述 |
| 发布窗口，合并 release 入 main | 生成 release→main 合并 PR 描述 |
| 用户指定源分支与目标分支 | 按 §三 模板填写并输出 |

---

## 正文

### 一、执行流程

1. 确认 **源分支**、**目标分支** 与当前仓库根（`git-base.md`）
2. 获取差异：`git log <目标>..<源> --oneline`、`git diff <目标>...<源> --stat`
3. 按变更归类：功能、修复、重构、配置、数据库等
4. 生成 `PR_MERGE_DESCRIPTION.md` 至 **`docs/local/`**（见 `project-conventions.md`）
5. 供审核者审查 **合并范围、Commit 历史、回归测试建议**

### 二、输出要求

| 项 | 值 |
| -- | -- |
| 文件名 | `PR_MERGE_DESCRIPTION.md` |
| 路径 | `docs/local/PR_MERGE_DESCRIPTION.md` |
| 格式 | 严格遵循 §三 模板 |

### 三、PR_MERGE_DESCRIPTION 模板

```markdown
## 基本信息
- PR 标题: [一句话总结合并变更，如：合并 feature/xxx 到 develop]
- 源分支: [如 feature/xxx]
- 目标分支: [如 develop 或 main]
- 合并类型: [功能合并 develop / 发布合并 main / 热修复合并]
- 影响范围: [前端/后端/数据库/配置/Android]
- 提交数量: [源分支相对于目标分支的提交数]

## 变更目标
- 类型: [功能合并/问题修复合并/性能优化合并/代码重构合并/发布合并]
- 说明: [一句话说明合并的目的]

## 变更内容
#### 主要变更
- `文件路径`: [变更说明，按模块或文件汇总]

#### 配置变更
- [如有则列出；无则删除本节]

#### 数据库变更
- [如有则列出；无则删除本节]

## Commit 记录
#### 功能新增
- [commit_hash] [提交时间]: [说明；无则删除本节]

#### 问题修复
- [commit_hash] [提交时间]: [说明；无则删除本节]

#### 代码重构
- [commit_hash] [提交时间]: [说明；无则删除本节]

#### 其他
- [commit_hash] [提交时间]: [说明；无则删除本节]

## 测试说明
- 测试范围: [单元测试/集成测试/手动测试/回归清单]
- 测试建议: [合并后须重点验证的场景，尤其跨模块或发布合并]
- 已执行验证: [命令或场景摘要，若有]

## 风险与回滚
- [发布合并须写：回滚策略、数据库迁移是否可逆；无显著风险可写「无」]
```

### 四、分场景要点

**feature → develop**

- 标题突出 **功能域** 与 epic/任务目录（若有）
- Commit 记录按 **feat/fix/refactor** 分组
- 测试说明：若任务 `实施计划.md` **已存在**，对齐其中的验证步骤；不得为写合并说明而补建计划

**release → main**

- 标题注明 **版本号或发布批次**
- 汇总自上次发布以来进入 develop 的 **变更面**；不仅列最后一次 commit
- **必须** 填写数据库/配置变更与回滚说明
- 测试说明强调 **生产回归** 与监控关注点

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `java/git-workflow.md` | develop/main 分支策略 |
| `java/pr-and-review.md` | 单次功能 PR 与代码审查 |
| `java/project-conventions.md` | 输出路径约定 |
| `git-base.md` | 合并前 Git 检查 |
| `doc-standards.md` | docs/local 与任务文档 |
