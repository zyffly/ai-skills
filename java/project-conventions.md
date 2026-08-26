<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description Java 项目约定：OpenAPI 注解示例与 PR 审查文档输出路径
-->

# Java 项目约定

## 适用范围

本技能补充 **Java/Spring 后端项目** 的文档落盘路径与 **OpenAPI（Swagger）注解** 书写风格。编码细节见 `coding-standards.md`；PR 正文模板见 `pr-and-review.md`。

---

## 触发场景

| 场景 | 动作 |
| ---- | ---- |
| 新增或修改 Controller 接口 | 按 §二 补充 `@Operation` / `@ApiResponse` |
| 代码审查完成，输出 PR 草稿 | 写入 `docs/local/CODE_REVIEW_AND_PR_DRAFT.md` |
| 生成分支合并 PR 描述 | 写入 `docs/local/PR_MERGE_DESCRIPTION.md` |
| 任务内单次 PR 描述 | 写入任务目录 `PR_DESCRIPTION.md` |

---

## 正文

### 一、PR 与审查文档输出路径

| 文档 | 固定文件名 | 输出位置 |
| ---- | ---------- | -------- |
| 代码审查 + PR 草稿 | `CODE_REVIEW_AND_PR_DRAFT.md` | **`docs/local/`** |
| 分支合并 PR 描述 | `PR_MERGE_DESCRIPTION.md` | **`docs/local/`** |
| 任务级 PR 描述 | `PR_DESCRIPTION.md` | **`docs/tasks/YYYYMMDD-feat-xxx/`** |

`docs/local/` 为本地工作区，默认由 `.gitignore` 忽略；是否纳入版本库以项目为准。

### 二、OpenAPI 注解参考示例

Controller 接口须声明 **summary**、**security**（若需认证）及 **典型响应**（含 JSON 示例）：

```java
@Operation(summary = "批量查询收藏状态", security = @SecurityRequirement(name = "bearerAuth"))
@ApiResponses({
    @ApiResponse(
        responseCode = "200",
        description = "查询成功",
        content = @Content(
            mediaType = "application/json",
            schema = @Schema(
                type = "object",
                example = "{\"statuses\":[{\"factoryId\":1001,\"favorited\":true},{\"factoryId\":1002,\"favorited\":false}]}"
            )
        )
    ),
    @ApiResponse(responseCode = "403", description = "无权限访问")
})
```

**要点：**

- `example` 使用 **合法 JSON 字符串**，反映真实字段名与类型
- 错误码（4xx/5xx）与项目统一错误体一致
- 接口契约变更须同步 `docs/` 下 API/领域契约文档（见 `doc-standards.md`）

---

## 相关文档

| 文档 | 关系 |
| ---- | ---- |
| `coding-standards.md` | Java 编码与分层 |
| `pr-and-review.md` | 审查清单与 PR 模板 A/B |
| `merge-pr.md` | 合并 PR 描述模板 |
| `doc-standards.md` | 文件头与 docs 结构 |
