<!--
@author zyf
@version v1.0.0
@since 2026-08-24
@description Java 编码规范：JPA/MapStruct 约定优先，叠加 Java 21、Spring Boot 3.5、MySQL 8 与 Spotless
-->

# Java 编码规范

## 适用范围

Java/Spring Boot 后端项目的日常开发、重构与代码审查。

## 触发场景

- 编写或修改 Controller、Service、Repository、DTO、Entity
- 代码审查、PR 准备
- 用户提及 Java 编码、JPA、MapStruct、分页查询

## 优先级说明

**本文约定优先**：「查询列表」「领域 DTO」「Service + Repository + JPA」等章节为权威定义；与下文「现代 Java 栈」冲突时，以本节前述约定为准。

---

## 一、查询列表规范

### 分页查询

- 使用 `findAll(Specification, Pageable)` 方法
- `Specification` 和 `Pageable` 均**不得**在 Service 层构建，必须在 Controller 层生成后通过参数传入 Service
- 分页页码从 **0** 开始，每页默认 **20** 条
- 当传入页码小于 0 时，页码自动设为 0
- 当传入每页条数小于等于 0 时，每页条数自动设为 20

### 非分页查询

- 使用 `findAll(Specification)` 方法
- `Specification` **不得**在 Service 层构建，必须在 Controller 层生成后通过参数传入 Service

---

## 二、领域 DTO 规范

DTO **不强制**使用 `record`，应根据实际情况决定：

- **使用 class + Lombok**：需要引用其他 DTO 数据时
- **使用 record**：无需引用其他 DTO 时

**补充（与上文不冲突）**：对外只读的 Request/Response（API 入参/出参、无内部可变状态）**优先**使用 `record`。

JPA Entity（DO/PO）：用标准 `class`（不用 `record`）。DO/DTO 属性用包装类（`Integer`/`Long`/`Boolean`），方法体内可用原始类型。

---

## 三、MapStruct 转换规范

使用 MapStruct 进行转换时，若字段类型和名称完全一致，则**无需**添加 `@Mapping` 注解。

---

## 四、Service + Repository + JPA 规范

### 1. 基本规范

- `XxxService` 的实现类**只能引用一个**与其实现**相匹配的** `XxxRepository`。条文里的 **Repository 指本领域持久化接口**；在 Spring Data JPA 中，该接口**通常** `extends JpaRepository<Entity, Id>`（或同时 `JpaSpecificationExecutor` 等）。**「不得引用其他 Repository」**指：不得再注入**另一业务领域**的 `YyyRepository`；对方领域的数据访问应出现在**对方的** `YyyServiceImpl` 内，由本类通过 **`YyyService`** 调用。本条**不**限制在同一实现类中注入多个 **Service**、配置、`RestClient`、消息客户端等**非仓储接口**依赖。
- 如需访问其他数据源，应通过对应的 Service 调用。
- 对于没有对应 Repository 的公共 Service，如需引用某个 Repository，也须通过对应的 Service 进行调用。
- **辨义**：本条禁止的是「一个 ServiceImpl 里出现**多个不同业务领域**的仓储接口」；**不**禁止持有**本领域**的那一个仓储，**不**表示「实现类里总共只能有一个 Spring 依赖」。

**合规（本领域 Repository + 其他领域 Service）**

```java
@Service
public class FooServiceImpl implements FooService {

    private final FooRepository fooRepository;
    private final BarService barService;

    public FooServiceImpl(FooRepository fooRepository, BarService barService) {
        this.fooRepository = fooRepository;
        this.barService = barService;
    }

    public void example() {
        fooRepository.findById(1L);
        barService.loadSomething(2L);
    }
}
```

**违规（同一 ServiceImpl 注入两个领域的仓储接口）**

```java
@Service
public class FooServiceImpl implements FooService {

    private final FooRepository fooRepository;
    private final BarRepository barRepository; // 违规

    public FooServiceImpl(FooRepository fooRepository, BarRepository barRepository) {
        this.fooRepository = fooRepository;
        this.barRepository = barRepository;
    }
}
```

### 2. JPA 常用方法

`ServiceImpl` 中用到**增删改查**应使用以下 JPA 常用方法：

- `T create(T t)`：内部调用 `save(t)`
- `T update(T t)`：内部调用 `save(t)`
- `T delete(T t)`：软删除时内部调用 `save(t)`，非软删除时内部调用 `delete(t)`
- `T deleteById(id)`：软删除时内部调用 `save(t)`，非软删除时内部调用 `deleteById(id)`
- `findAll(@Nullable Specification<T> spec, Pageable pageable)`：分页查询
- `findAll(@Nullable Specification<T> spec)`：非分页查询
- `findById(long)`：内部调用 `findById(id)`
- `count(@Nullable Specification<T> spec)`：内部调用 `count(spec)`
- `existsById(long)`：内部调用 `existsById(id)`

### 3. 特殊场景（不适用上述常用方法的情况）

#### 1. 批量操作场景

- **批量创建**：Excel 导入、数据迁移等，应使用 `saveAll()` 或 JDBC 批量操作
- **批量更新**：批量修改状态、批量软删除，应使用批量 UPDATE 而非多次 `save()`
- **批量删除**：清空过期数据等，应使用 `deleteInBatch()` 或 JPQL 批量删除

#### 2. 复杂业务逻辑场景

- **级联操作**：创建父实体时同时创建子实体，应在 Service 层编排
- **业务校验后的条件更新**：库存扣减、乐观锁（`@Version`）等，封装专用方法
- **状态机驱动的更新**：状态变更触发多个业务动作，封装专用方法

#### 3. 查询优化场景

- **动态投影查询**：只查部分字段，用 `findBy...` 或 JPQL `new DTO`
- **关联抓取优化**：避免 N+1，用 `@EntityGraph` 或 `fetch join`
- **复杂聚合查询**：统计报表用原生查询或聚合函数

#### 4. 逻辑删除特有场景

- **恢复已删除数据**：专用 `restore()` 方法
- **物理删除已软删除数据**：`deleteInBatch()` 或原生 DELETE
- **唯一索引冲突处理**：软删除 + 唯一索引场景，先物理删除或复用旧记录

#### 5. 事务边界特殊场景

- **只读事务查询**：报表导出等用 `@Transactional(readOnly = true)`
- **跨 Service 事务一致性**：转账等聚合业务，提供聚合方法而非暴露单个 CRUD

#### 6. 缓存场景

- **缓存穿透保护**：布隆过滤器或空对象缓存
- **缓存刷新专用方法**：提供 `refresh(String cacheKey)`

#### 7. 审计/日志特殊需求

- **敏感操作记录**：删除管理员等，封装专用方法并记录审计
- **数据快照对比**：提供 `updateWithSnapshot()`

#### 8. 数据权限场景

- **自动注入权限条件**：多租户系统，Service 层强制追加租户条件
- **行级安全策略**：不同角色数据范围，Service 层追加权限条件（特殊场景）

#### 9. 分页特殊处理

- **大数据量导出**：游标或流式处理，不用标准分页
- **跨数据源分页**：内存分页，不调用单源 `findAll`

---

## 五、Service 层返回 DTO

- 首先要满足第四节的 **Service + Repository + JPA 规范**
- **如无特殊场景**，Service 层**必须返回 DTO**；仅在 Service 之间关联处理时，可返回实体类

---

## 六、命名规范

- 类：`UpperCamelCase`；DO/DTO/VO 后缀全大写（`UserDTO` ✓，`UserDto` ✗）
- 方法/变量：`lowerCamelCase`；常量：`UPPER_SNAKE_CASE`
- **boolean 字段：禁止 `is` 前缀**（`deleted` ✓，`isDeleted` ✗），DB 列和 Java 属性均适用
- 表/列：`snake_case`；boolean 列用 `BOOLEAN`（非 `is_xxx TINYINT`）

---

## 七、现代 Java 21

- 优先 `switch` 表达式 + 模式匹配（`instanceof` pattern）
- 多行字符串用文本块 `"""..."""`，**禁止 `+` 拼接**
- Optional 链式调用：禁止 `isEmpty()/isPresent()` 后直接 `.get()`；用 `filter/flatMap/map/ifPresent/orElseGet`
- I/O-bound 异步：**优先 Virtual Threads**（`Executors.newVirtualThreadPerTaskExecutor()`）
- **禁止 `new Thread()`**；线程池用 `ThreadPoolExecutor` 或 Virtual Thread

---

## 八、Spring Boot 3.5

- **强制构造器注入**（`@RequiredArgsConstructor`）；**禁止 `@Autowired` 字段注入**
- **禁止 `RestTemplate`**（已退化）；用 `RestClient` 或 `@HttpExchange`
- 命名空间：**只用 `jakarta.*`**，不用 `javax.*`

---

## 九、MySQL 8

- **禁止 `SELECT *`**；MyBatis 用 `#{}` 不用 `${}`
- 禁止零日期，用 `NULL` 或 `CURRENT_TIMESTAMP`

---

## 十、安全与防御

- `equals()` 常量在左：`"SUCCESS".equals(status)` ✓
- **枚举比较同理**：`Enum.CONSTANT.equals(value)` ✓
- `BigDecimal`：`new BigDecimal(String)` 或 `BigDecimal.valueOf()`；比较用 `compareTo()`

---

## 十一、Spotless 自动化格式化

每次编辑 Java 文件后必须执行（**必须通过 `-DspotlessFiles` 精确指定本次修改的文件**）：

```bash
mvn spotless:apply -DspotlessFiles=".*ClassName\.java" -f <module>/pom.xml
mvn spotless:check -DspotlessFiles=".*ClassName\.java" -f <module>/pom.xml
```

格式：**AOSP**（4-space 缩进、K&R 括号、100 字符行宽），由 `google-java-format` 自动执行。

---

## 十二、代码审查速查

- [ ] boolean 字段无 `is` 前缀
- [ ] 无 `@Autowired` 字段注入
- [ ] 无 `RestTemplate`，无 `javax.*`
- [ ] 对外只读 Request/Response 优先 `record`；领域 DTO 按第二节规则
- [ ] Specification/Pageable 在 Controller 构建，不在 Service
- [ ] ServiceImpl 仅持有本领域 Repository
- [ ] Optional 链式调用，无 `.get()` 裸调用
- [ ] 枚举/字符串 `equals` 常量在左
- [ ] 多行字符串用文本块
- [ ] Spotless 已通过

## 相关文档

- `skills/java/git-workflow.md` — Git 与 PR 流程
- `skills/java/pr-and-review.md` — PR 描述与审查清单
