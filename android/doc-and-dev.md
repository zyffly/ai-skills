<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description Android 文档体系与文档先行开发工作流
-->

# Android 文档与开发

## 适用范围

使用 **Groovy (build.gradle)** 构建的 Android 客户端项目。建立 **文档即代码**、**文档先行** 的 AI 协同开发体系。

## 触发场景

- 新建或维护 Android 客户端功能、UI、本地存储、路由。
- AI 参与 Android 需求分析、方案设计、代码生成前。
- 任务需创建 `docs/tasks/` 三件套或同步架构/存储/路由文档。

---

## 一、核心思想

1. **文档即代码 (Docs as Code)**：技术决策、UI 状态机、路由跳转、规范均以 Markdown 存于 `docs/`，与代码同版本管理。
2. **文档先行**：编码前在任务目录产出 **设计方案.md**（含 ViewState、接口与存储变更），人类确认后再实施。
3. **与 common 协作对齐**：任务目录、设计门控、验证与检查点遵循 `common/design.md`、`common/doc-standards.md`、`common/plan-and-execute.md`。

---

## 二、标准化文档结构

```text
[android-project]/
├── docs/
│   ├── standards/
│   │   ├── CONTRIBUTING.md            # Kotlin/Compose/Git 规范
│   │   └── PR_CHECKLIST.md            # 合并自检（UI 走查、内存、权限）
│   ├── 1_Architecture_Overview.md     # Clean Architecture、DI、技术栈
│   ├── 2_Navigation_State_Flow.md     # 路由与全局状态（Route、Args、Auth）
│   ├── 3_Local_Storage_Design.md      # Room、DataStore
│   ├── 4_UI_Component_Library.md      # 设计系统/组件规范
│   ├── ADR/                           # 架构决策记录
│   ├── local/                         # 本地草稿（Git 忽略）
│   └── tasks/
│       └── YYYYMMDD-feat-xxx/
│           ├── 详细设计方案.md
│           ├── 实施计划.md
│           ├── 实施记录.md
│           └── 视觉验收报告.md         # 可选：截图对比
├── app/build.gradle
├── build.gradle
└── README.md                          # 导航至 docs/
```

`.gitignore` 须包含 `docs/local/`。

---

## 三、四层文档体系

### 第一层：项目入口 (`README.md`)

- 项目职责、开发环境（JDK 17+、Gradle 8.x+）、多渠道说明
- 指向 `docs/standards/`：AI 与人类须遵守的开发准则

### 第二层：高阶设计与契约 (`docs/` 根)

| 文档 | 内容 |
| ---- | ---- |
| `standards/CONTRIBUTING.md` | Groovy 依赖管理、Compose 命名、ViewModel 状态管理 |
| `1_Architecture_Overview.md` | Clean Architecture（Data/Domain/UI）；Mermaid 模块依赖图 |
| `2_Navigation_State_Flow.md` | 路由表：Route Path、Required Args、Auth Required |
| `3_Local_Storage_Design.md` | Room 表结构；Entity 变更时作为 **数据真相源** 同步更新 |
| `4_UI_Component_Library.md` | 设计系统、设计稿链接、组件用法 |

### 第三层：代码级文档

- **KDoc**：ViewModel 的 `ViewState`、`UserIntent` 等须有清晰注释
- **Compose Previews**：组件须提供 Loading/Success/Empty/Error 等状态的 `@Preview`

### 第四层：任务驱动归档 (`docs/tasks/`)

| 文档 | 内容 |
| ---- | ---- |
| 详细设计方案.md | ViewState 结构、接口 Mock、Room 迁移策略；须通过 `common/design.md` 设计确认门控 |
| 实施计划.md | 步骤如：Mock → Room → ViewModel → UI 联调 |
| 实施记录.md | 过程、Bug、Android 版本兼容处理 |
| 视觉验收报告.md | 截图对比与自测（可选） |

---

## 四、文档先行工作流

| 步骤 | 执行者 | 动作 |
| ---- | ------ | ---- |
| 1. 需求初稿 | 人类 | 在 `docs/local/` 放入 UI 需求或交互说明 |
| 2. 方案建模 | AI | 读 `1_Architecture_Overview.md`；在 `docs/tasks/YYYYMMDD-feat-name/` 创建 **详细设计方案.md** |
| 3. 方案核对 | 人类 | 审核 ViewState 是否冗余、接口与存储变更是否合理 |
| 4. 计划确认 | 人类 | 批准实施计划（见 `common/plan-and-execute.md`） |
| 5. 任务执行 | AI + 人类 | 按 plan 编码；每步验证 |
| 6. 同步检查点 | AI | 见 §五 |
| 7. 收尾 | AI | 更新实施记录、检查点；PR 前自检 `PR_CHECKLIST.md` |

---

## 五、集成化同步检查点

1. **构建文件同步**：`build.gradle` 新增依赖后，更新 `1_Architecture_Overview.md` 技术栈列表。
2. **数据契约同步**：Entity/DTO 变更须 **同一提交** 更新 `3_Local_Storage_Design.md` 或 `2_Navigation_State_Flow.md`。
3. **Room 版本**：表结构变更须 bump Room schema 版本，并更新存储设计文档。
4. **任务闭环**：`实施记录.md` 含最终自测说明或截图/视频链接（如有）。
5. **换行符**：编辑源码时保持仓库约定换行符，避免仅 CRLF/LF 噪声 diff（见 `common/collaboration.md`）。

---

## 六、与 common/java 的衔接

| 场景 | 应读文档 |
| ---- | -------- |
| 任务目录与三件套 | `common/doc-standards.md` |
| 设计方案与终态 | `common/design.md` |
| 计划与逐步实施 | `common/plan-and-execute.md` |
| 验证 | `common/verification.md` |
| 检查点/跨会话 | `common/checkpoint-and-recovery.md` |
| 极简 UI 小改 | `common/minimal-change.md` |
| PR 描述（若后端联调） | `java/pr-and-review.md` |

Android 任务 **默认不走** Java 集成测试阶段机；若含后端联调，另读 `java/integration-test.md`。

---

## 七、Android 设计自检（编码前）

- [ ] ViewState / UserIntent 结构已在设计方案中定义
- [ ] 路由变更已更新 `2_Navigation_State_Flow.md` 或方案中给出终态
- [ ] Room/Entity 变更已给出表结构终态
- [ ] 新增依赖已计划更新 Architecture 文档
- [ ] Preview 覆盖主要 UI 状态
- [ ] 设计方案已通过人类确认（门控）

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `common/design.md` | 设计阶段与终态视图 |
| `common/doc-standards.md` | 任务目录与文件头 |
| `common/scenario-routing.md` | Android 开发场景路由 |
| `common/collaboration.md` | 语义模式与输出红线 |
