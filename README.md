<!--
@author zyf
@version v1.2.0
@since 2026-08-24
@description skills 库索引：common / java / android 协作与规范入口
-->

# skills 库索引

本仓库是 **人机协作与工程规范** 的权威正文，工具无关，纯 Markdown。Agent 与人类按场景阅读对应文档，不依赖特定 IDE 或规则同步机制。

目录即域：`common/` 通用协作，`java/` Java/Spring 后端，`android/` Android 客户端。

## 入口

| 第一步 | 文档 |
| ------ | ---- |
| 任意任务 | [`common/collaboration.md`](common/collaboration.md) |
| 不知读哪篇 | [`common/scenario-routing.md`](common/scenario-routing.md) |

## common（通用）

| 文档 | 用途 |
| ---- | ---- |
| [collaboration.md](common/collaboration.md) | 协作总则：语义操作模式、输出红线、执行环、人机门控与规则优先级 |
| [scenario-routing.md](common/scenario-routing.md) | 场景路由：任务类型 → 应读文档与关键门控 |
| [agent-state.md](common/agent-state.md) | Agent 协作六态：路由/设计/执行/验证/阻塞/恢复 |
| [workspace-boundary.md](common/workspace-boundary.md) | 工作区边界：当前项目识别、参考项目只读 |
| [design.md](common/design.md) | 设计阶段：终态视图、评审定稿与模板骨架 |
| [plan-and-execute.md](common/plan-and-execute.md) | 计划编制、确认门控、分阶段实施与记录同步 |
| [verification.md](common/verification.md) | 三层验证、失败处理、完成判定与证据 |
| [checkpoint-and-recovery.md](common/checkpoint-and-recovery.md) | 检查点写入、恢复流程与跨项目前置 |
| [minimal-change.md](common/minimal-change.md) | 极简变更：进入条件、四步闭环与升级标准流程 |
| [doc-standards.md](common/doc-standards.md) | 任务三件套（终态简称，按阶段创建）、文件头、函数注释与 docs 组织 |
| [cross-project.md](common/cross-project.md) | 跨项目协作：升级条件、协调/实施分层与状态双层 |
| [git-base.md](common/git-base.md) | Git 通用：开工前置检查、提交格式、分步暂存、风险禁区；每次 commit/push 须人类确认 |

## java

| 文档 | 用途 |
| ---- | ---- |
| [coding-standards.md](java/coding-standards.md) | Java 编码：JPA/MapStruct 优先，叠加 Java 21、Spring Boot 3.5、MySQL 8、Spotless |
| [git-workflow.md](java/git-workflow.md) | 分支、任务启动检查、PR、版本号与规则接入 |
| [pr-and-review.md](java/pr-and-review.md) | 代码审查清单、严重性分级与 PR 描述 |
| [merge-pr.md](java/merge-pr.md) | feature→develop、release→main 合并 PR 模板 |
| [project-conventions.md](java/project-conventions.md) | OpenAPI 注解示例与 PR 审查文档落盘路径 |
| [integration-test.md](java/integration-test.md) | 集成测试目录、阶段机、门禁与场景格式 |
| [delegation-prompts.md](java/delegation-prompts.md) | 委派与续跑：自包含 prompt，无对话历史依赖 |

## android

| 文档 | 用途 |
| ---- | ---- |
| [doc-and-dev.md](android/doc-and-dev.md) | 四层文档体系、文档先行工作流与构建前 JDK 对齐 |
| [unit-test.md](android/unit-test.md) | Android 单测：生产与测试边界、夹具线程、耗时口径与证据 |
