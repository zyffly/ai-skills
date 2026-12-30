<!--
@author zyf
@version v1.1.0
@since 2026-08-24
@description Android 文档体系、文档先行开发工作流与构建前 JDK 对齐
-->

# Android 文档与开发

## 适用范围

Android 客户端项目。文档体系默认按 Groovy `build.gradle`；JDK 对齐（§八）同时适用于 Kotlin DSL。建立 **文档即代码**、**文档先行** 的 AI 协同开发体系。

## 触发场景

- 新建或维护 Android 客户端功能、UI、本地存储、路由。
- AI 参与 Android 需求分析、方案设计、代码生成前。
- 任务需按阶段创建 `docs/tasks/` 文档或同步架构/存储/路由文档。
- 执行构建、单测或打包前；构建报 JDK / jlink / class file version 类错误。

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
│       └── YYYYMMDD-feat-xxx/          # 下列为走完标准流程后的终态；当前阶段按门控创建
│           ├── 详细设计方案.md         # 进入设计阶段即可
│           ├── 实施计划.md             # 设计定稿后与记录同时创建
│           ├── 实施记录.md             # 与计划同时创建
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
| 2. 方案建模 | AI | 读 `1_Architecture_Overview.md`；在 `docs/tasks/YYYYMMDD-feat-name/` 创建 **详细设计方案.md**（此时不创建计划/记录） |
| 3. 方案核对 | 人类 | 审核 ViewState 是否冗余、接口与存储变更是否合理 |
| 4. 设计定稿后 | AI + 人类 | 设计确认后 **同时** 创建实施计划与实施记录骨架；人类批准计划（见 `common/plan-and-execute.md`） |
| 5. 任务执行 | AI + 人类 | 按 plan 编码；每步验证；构建/单测前先做 §八 |
| 6. 同步检查点 | AI | 见 §五 |
| 7. 收尾 | AI | 更新实施记录、检查点；PR 前自检 `PR_CHECKLIST.md` |

---

## 五、集成化同步检查点

1. **构建文件同步**：`build.gradle` 新增依赖后，更新 `1_Architecture_Overview.md` 技术栈列表。
2. **数据契约同步**：Entity/DTO 变更须 **同一提交** 更新 `3_Local_Storage_Design.md` 或 `2_Navigation_State_Flow.md`。
3. **Room 版本**：表结构变更须 bump Room schema 版本，并更新存储设计文档。
4. **任务闭环**：若 `实施记录.md` **已存在**，含最终自测说明或截图/视频链接（如有）。不得为闭环补建记录。
5. **换行符**：编辑源码时保持仓库约定换行符，避免仅 CRLF/LF 噪声 diff（见 `common/collaboration.md`）。

---

## 六、与 common/java 的衔接

| 场景 | 应读文档 |
| ---- | -------- |
| 任务目录与三件套（终态简称，按阶段创建） | `common/doc-standards.md` |
| 设计方案与终态 | `common/design.md` |
| 计划与逐步实施 | `common/plan-and-execute.md` |
| 验证 | `common/verification.md` |
| 检查点/跨会话 | `common/checkpoint-and-recovery.md` |
| 极简 UI 小改 | `common/minimal-change.md` |
| 构建/单测前 JDK | 本文 §八；记录格式见 `common/verification.md` |
| Android 单测 | `android/unit-test.md` |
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

## 八、构建前：静态对齐 JDK

执行构建、单测或打包前先完成本节。版本结论必须来自静态查询，**不得靠试跑反推，不得逐个 JDK 试**。

| 步 | 查什么 | 说明 |
| -- | ------ | ---- |
| 1 | 目标模块字节码目标：`compileOptions` 的 `sourceCompatibility` / `targetCompatibility`，以及 `kotlinOptions { jvmTarget }` | Kotlin DSL 写作 `jvmTarget = JvmTarget.JVM_17`。多模块不一致时，以本次构建的目标模块为准。若启用 `jvmToolchain` / `java.toolchain`，**只约束编译 JDK**，不得用来抬高步骤 2 的 Gradle JVM 下限 |
| 2 | 根工程 AGP 版本（根 `build.gradle` / `build.gradle.kts` / version catalog） | **运行 Gradle 的 JDK** = 该 AGP 官方支持范围 ∩ **不低于**步骤 1 的 `compileOptions` / `jvmTarget`（**不是** toolchain 版本，也 **不是**「等于 `jvmTarget`」）。官方范围见该 AGP 版本发行说明。在本机已装 JDK 中取落入该范围的路径 |

步骤 2 交集为空（字节码目标高于 AGP 支持范围等）→ **项目声明冲突**，按 `common/collaboration.md` 停手上报，不要报成「缺 JDK」。范围内无已装 JDK → 才按缺 JDK 停手上报。

文件与 IDE 中的值只表示 **当前被固定成什么**，不是最终答案：

| 来源 | 位置 | 是否影响 `./gradlew` |
| ---- | ---- | -------------------- |
| `org.gradle.java.home` | 项目 `gradle.properties` 或 `~/.gradle/gradle.properties`（被注释 = 未用此项固定） | 是 |
| IDE Gradle JDK | 项目级 `.idea/gradle.xml` 的 `gradleJvm` | **否**，仅 IDE 内构建 |
| `JAVA_HOME` | 进程环境 | 是（未被 `org.gradle.java.home` 覆盖时） |

命令行实际采用的优先级：`-Dorg.gradle.java.home`（必须对齐步骤 2 的结论）> 项目/`~/.gradle` 的 `org.gradle.java.home` > `JAVA_HOME`。与步骤 2 不一致时，**不要改仓库配置**（任务未要求则不改），对该次命令传 `-Dorg.gradle.java.home`。不要指望 `gradleJvm` 影响命令行。

| 现象 | 含义 | 处置 |
| ---- | ---- | ---- |
| `JdkImageTransform` / `jlink.exe` 失败 | 运行 Gradle 的 JDK 高于当前 AGP 支持范围 | 按步骤 2 换到范围内已装 JDK，用 `-D` 传入 |
| `Unsupported class file major version`、插件 `NoSuchMethodError` | Gradle JVM 与 AGP / Kotlin 插件不符 | 同上 |
| IDE 能编、命令行失败（或反之） | CLI 不读 `gradleJvm`，且命令行未按步骤 2 覆盖 | 对该次命令传 `-D` |
| 写 Gradle 缓存失败 / `*.zip.lck (拒绝访问)` | `GRADLE_USER_HOME` 落在只读或受限目录 | 放行该目录，或把 `GRADLE_USER_HOME` 指到可写路径；按 `collaboration.md` 停手上报 |

```bash
# Windows 用 gradlew.bat
./gradlew :<module>:test<Flavor><BuildType>UnitTest --tests "<包名>.<测试类>" --console=plain \
  -Dorg.gradle.java.home=<本机已装且满足步骤 2 的 JDK 路径>
```

证据与验证记录格式见 `common/verification.md`。

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `common/design.md` | 设计阶段与终态视图 |
| `common/doc-standards.md` | 任务目录与文件头 |
| `common/verification.md` | 构建/单测证据与记录格式 |
| `common/scenario-routing.md` | Android 开发场景路由 |
| `android/unit-test.md` | JVM/Robolectric 单测边界、线程与证据 |
| `common/collaboration.md` | 语义模式与输出红线 |
