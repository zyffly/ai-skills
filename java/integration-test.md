<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description Java 集成测试：目录结构、阶段机、门禁、场景格式、日志与 PR 协调
-->

# 集成测试

## 适用范围

Java/Spring 后端项目的 **集成测试**（多组件联调、API 冒烟、权限矩阵、PR 门禁）。不替代单元测试；与 `common/verification.md` 中 **权限/安全矩阵验证** 衔接。

## 触发场景

- 功能开发进入设计方案 **检查点 A**（判断是否更新测试方案/场景/数据）。
- PR 前 **检查点 B**（约定 scope 的执行 + test_run 或登记豁免）。
- 用户要求编写/执行集成测试、环境准备、场景修复回测。
- 开发任务与测试任务需跨会话续跑。

---

## 一、测试目录结构

```text
docs/tests/
├── TESTING_PLAN_{profile}.md       # 测试方案总览（目标、边界、场景清单、门禁状态）
├── ENVIRONMENT_{profile}.md        # 环境配置（curl 前置变量、Token、BASE URL）
├── DATA_{profile}.md               # 测试数据（种子 SQL、API 预置数据）
├── scenarios/
│   └── SCENARIO_{id}_{profile}.md    # 单场景用例（shell+curl + jq 断言）
├── scripts/
│   ├── run_*.sh                    # 套件执行脚本
│   ├── acquire_jwt_token.sh        # Token 获取工具
│   └── tc_*.sh                     # 单场景脚本
├── logs/
│   └── test_run_{profile}_{scope}_{timestamp}.md   # 执行日志
└── templates/                      # 用例模板（可选）
```

- **profile**：测试方案名，如 `rbac-admin`、`default`
- **scope**：执行范围，如 `PR-MIN`、`A1-A4`、`EXPANSION`

### ENVIRONMENT 文档精准度要求（重要）

`ENVIRONMENT_{profile}.md` 是团队协作复用的关键，必须 **精确、可复现**：

**必含内容：**

- **系统依赖与版本**：Docker/MySQL/Redis/Nacos 等版本号、容器名
- **本地环境检查命令**：如何验证依赖已就绪（`docker ps`、`mysql -e "SELECT 1"` 等）
- **构建命令**：精确到模块的 Maven 命令（含 `-f <module>/pom.xml`）
- **启动命令**：完整命令 + 环境变量 + JVM 参数
- **健康检查**：启动后如何验证服务可用（`curl -k <health endpoint>`）
- **Token 获取**：鉴权脚本路径 + 参数说明
- **BASE URL**：协议、域名、端口
- **本地 hosts 配置**：如需要 `/etc/hosts` 映射

**维护要求：**

- 环境变更时 **同步更新** 此文档
- **勿写「参考某处配置」** — 关键值直接写出
- 新成员应能 **仅凭此文档** 完成本地初始化并跑通冒烟

---

## 二、与开发任务的关系

同一 feature 的任务目录结构：

```text
docs/tasks/YYYYMMDD-feat-xxx/            # 下列设计/计划/记录为终态；当前阶段按门控，未确认可只有设计
├── 详细设计方案.md
├── 实施计划.md                          # 设计定稿后与记录同时创建
├── 实施记录.md
├── 跨项目协调.md                    # 跨项目时（见 common/cross-project.md）
├── CODE_REVIEW_AND_PR_DRAFT.md
├── 集成测试子计划.md                 # 测试范围、检查点 A/B
├── 任务状态.yaml                     # 开发检查点（见 common/checkpoint-and-recovery.md）
└── 测试状态.yaml                     # 测试门禁与阶段（可选；简单任务可省略）
```

### 检查点约定

| 检查点 | 时机 | 动作 |
| ------ | ---- | ---- |
| **A** | 设计方案确认时 | 判断是否需要更新 TESTING_PLAN / SCENARIO / DATA |
| **B** | PR 前 | 至少完成约定 scope 的执行 + test_run（或登记豁免） |

### PR 前最少要求

| 情况 | 要求 |
| ---- | ---- |
| 小修（不改接口/场景） | 单测 + 相关 smoke；不生成 test_run 须在实施记录登记豁免原因 |
| 功能 feature | 用例更新 + 目标场景 exec + test_run |
| hotfix | 按风险执行 smoke 或 exec；生产相关不得仅以单测替代 |

### 与开发验证的分工

- **单元测试**：开发实施环内，见 `plan-and-execute.md` 与 `verification.md` **编译/运行验证**
- **集成测试**：多组件/API/权限矩阵，以 test_run 为可审计证据
- **权限/安全矩阵**：写操作场景的 SCENARIO 须覆盖合法通过 + 非法被拒（403/401），与 `verification.md` 权限/安全验证一致

---

## 三、阶段机（Harness）

集成测试任务按以下 **phase** 顺序推进；**不得跳过硬门禁**。

| phase | 名称 | 主要产出 |
| ----- | ---- | -------- |
| `routing` | 任务识别 | 声明 profile、runtimeMode、scope |
| `plan` | 方案 | TESTING_PLAN、集成测试子计划 |
| `env` | 环境 | ENVIRONMENT 就绪、environment_log |
| `data` | 数据 | DATA 就绪、test_data_log |
| `case_verify` | 用例验证 | 场景脚本可执行、case_verification |
| `automation` | 自动化 | run_*.sh / tc_*.sh 就绪 |
| `exec` | 执行 | test_run 日志 |
| `repair` | 修复回测 | 失败项修复 + 重跑 |

### 执行流程（每回合）

1. **读取或初始化测试状态**：优先 `docs/tasks/<feat>/测试状态.yaml`；独立测试任务用 `docs/tests/tasks/<任务>/测试状态.yaml`；Profile 级长期状态可用 `docs/tests/测试状态.yaml`
2. **解析上下文**：`planProfile`、`runtimeMode`（如 `db`、`local`、`dev`）、`scope`
3. **判定目标 phase**：根据用户意图与当前 phase，不得跳过硬门禁
4. **检查门禁**：读取 `docs/tests/logs/` 相关日志 **最新一条**；未通过则暂停并说明缺项
5. **执行本 phase 文档与命令**
6. **验证与证据**：每步按 `verification.md` 记录；失败按 `agent-state.md` 进入阻塞
7. **更新测试状态**：阶段完成、会话结束前、阻塞时写入 phase、gates、nextAction
8. **阶段边界门控**：结构性变更（方案/场景分层/依赖/契约）须人类确认

### 与开发执行环的映射

| 开发阶段 | 测试 phase |
| -------- | ---------- |
| 理解/边界 | routing |
| 设计/计划 | plan |
| 实施（准备） | env、data |
| 实施（就绪） | case_verify、automation |
| 实施 | exec |
| 验证 | 各 phase 内嵌 |
| 检查点/恢复 | 各 phase 边界 + 任务状态/测试状态 |
| 阻塞 | agent-state |

---

## 四、门禁（gates）最小集

| 门禁键 | 含义 | 可进入 |
| ------ | ---- | ------ |
| `environment_log` | `environment_log_{profile}.md` 最新记录为成功 | `data` 及之后 |
| `test_data_log` | `test_data_log_{profile}.md` 最新记录为成功 | `case_verify` 及之后 |
| `case_verification` | 范围内用例验证日志达标 | `exec` |
| `exec_log` | 已生成当次 `test_run_*` | `repair`（针对失败项） |

| 门禁（汇总） | 条件 | 含义 |
| ------------ | ---- | ---- |
| 环境就绪 | ENVIRONMENT 中 Token 获取成功 | 可进入数据准备 |
| 数据就绪 | 种子 SQL/API 数据加载成功 | 可进入用例执行 |
| 用例就绪 | 范围内用例验证脚本可执行 | 可进入执行阶段 |
| 执行通过 | test_run 生成且全部 PASS | PR 门禁满足 |

小修不执行完整检查点 B 时，须在实施记录写明 `exemptionReason`、`smokeScope` 与证据。

---

## 五、测试状态文件（字段语义）

文件名建议：`测试状态.yaml`（任务目录内）或项目约定的等价名称。**字段语义**如下：

```yaml
taskDir: docs/tasks/YYYYMMDD-feat-xxx    # 关联开发任务（可选）
planProfile: default                     # 对应 TESTING_PLAN / ENVIRONMENT profile
runtimeMode: local                       # local | db | dev | ...
scope: PR-MIN                            # 本次执行范围
phase: env                               # 当前阶段机 phase
gates:
  environment_log: pass                  # pass | fail | pending
  test_data_log: pending
  case_verification: pending
  exec_log: pending
nextAction: 完成 ENVIRONMENT 文档并跑 environment_log
humanGate:
  required: false                        # 结构性变更时为 true
fastPath:
  status: none                           # none | active | exited
  reason: ""
lastUpdated: 2026-08-24T10:00:00+08:00
```

---

## 六、场景文件格式

```markdown
# {id}: {场景名称}

**场景 ID**: {id}
**方案**: {profile}
**标签**: `@smoke` `@api` `@security`
**前置条件**: E0 ✅, D0 ✅

## 场景概述
简要说明验证目标和范围。

### TC-{id}-001: {用例名称}

**标签**: `@smoke`
**步骤**: 使用 curl + jq 调用 API（示例见 `docs/tests/scripts/tc_*.sh`）

**期望**:
- HTTP 200；`success == true`
- `.data.xxx` == "expected"
```

每个场景须包含：场景 ID、名称、前置条件、步骤、断言（状态码、jq 路径）、清理（如需要）。

### 权限/安全场景要求

- 每个 **写操作** 场景至少包含：合法角色通过 + 非法角色被拒（403/401）
- test_run 结果汇总即为权限矩阵的 **可审计证据**

---

## 七、执行脚本模式

```bash
#!/usr/bin/env bash
set -euo pipefail
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# 环境准备：从 ENVIRONMENT 文档提取或 source 变量定义
# BASE=... TOKEN=...

bash "${SCRIPT_DIR}/tc_a1_${profile}.sh"
bash "${SCRIPT_DIR}/tc_a2_${profile}.sh"

echo "=== 执行完成 ==="
```

---

## 八、test_run 日志格式

```markdown
# test_run_{profile}_{scope}_{timestamp}

**方案**: {profile}
**范围**: {scope}
**环境**: {runtimeMode}
**分支**: {branch}
**执行时间**: {timestamp}

## 结果汇总

| 场景 | 用例数 | 通过 | 失败 | 跳过 |
| ---- | ------ | ---- | ---- | ---- |
| A1   | 3      | 3    | 0    | 0    |

## 失败详情

### TC-XX-001
- 失败类型：INITIAL / REGRESSION
- 根因：...
- 修复：...
- 回测：PASS / FAIL
```

---

## 九、测试快路径

满足 **全部** 条件时可走快路径：

- 范围单一（单 TC 回测、单场景冒烟、只读日志分析）
- 不涉及结构性变更（方案/场景分层/依赖/契约）
- 相关门禁已满足或仅需只读确认
- 验证可在单轮内完成

不满足时 **必须升级** 回标准阶段机，并在测试状态中记录 `fastPath.status: exited` 与原因。

---

## 十、跨项目测试

测试范围涉及两个及以上仓库时：

1. 先按 `common/cross-project.md` 完成协调层升级与人类确认
2. 协调文档含联合验证结论；各项目维护 **本地** 测试状态，不得用单项目状态替代协调结论
3. 联调 scope 在 `集成测试子计划.md` 与 TESTING_PLAN 中显式声明

---

## 十一、集成测试子计划最小结构

任务目录内 `集成测试子计划.md` 建议包含：

```markdown
# 集成测试子计划

## 1. 关联任务
- 开发任务目录：
- planProfile：
- PR 门禁：是 / 否

## 2. 范围
- scope：
- 场景清单：
- 豁免说明（如有）：

## 3. 检查点
- A（设计后）：已完成 / 待办
- B（PR 前）：已完成 / 待办 / 豁免

## 4. 证据
- test_run 路径：
- environment_log / test_data_log 路径：
```

---

## 十二、检查清单

- [ ] 已进入测试域且已读取/初始化测试状态
- [ ] 已声明 planProfile、runtimeMode、scope 与目标 phase
- [ ] 进入 data/case_verify/exec 前已检查对应门禁
- [ ] 实质性步骤均有验证结论与证据
- [ ] 阶段边界或跨会话前已更新测试状态
- [ ] 快路径判定失败时已升级并记录原因
- [ ] 跨项目测试已先完成协调层确认
- [ ] feature PR 前检查点 B 已满足或已登记豁免
- [ ] 写操作场景已覆盖权限/安全矩阵

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `common/verification.md` | 权限/安全验证、证据格式 |
| `common/plan-and-execute.md` | 开发任务检查点 A/B |
| `common/checkpoint-and-recovery.md` | 任务状态与跨会话恢复 |
| `common/cross-project.md` | 跨项目联调 |
| `common/agent-state.md` | 阻塞与升级 |
| `java/delegation-prompts.md` | 委派测试子任务 |
| `java/pr-and-review.md` | PR 测试检查清单 |
