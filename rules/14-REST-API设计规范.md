---
name: REST-API设计规范
weight: 12
---
# REST API 设计规范

## 1. URL规范
统一URL前缀：`/api/v1/资源名`

## 2. HTTP方法语义

| 方法 | 用途 | 示例 |
|------|------|------|
| GET | 查询 | GET /users、GET /users/{id} |
| POST | 创建 | POST /users |
| PUT | 全量更新 | PUT /users/{id} |
| PATCH | 局部更新 | PATCH /users/{id} |
| DELETE | 删除 | DELETE /users/{id} |

## 3. 分页参数
统一分页：`?page=1&pageSize=20`

## 4. 错误响应
遵循 RFC 7807 Problem Details 标准格式。

## 5. 数据输出
禁止返回原始数据库实体，统一使用 DTO 对外输出。

---

## 6. 芋道（yudao-boot-mini）接口约定

> **通用规范为准，芋道约定为辅。** 芋道框架的接口风格与第 1~5 节（RESTful）**不同**：路径不是 `/api/v1/资源名`，而是按端前缀 + 模块 + 业务动作。**在芋道项目内**，URL 前缀与动作式路径是框架强制（`WebProperties` 固定映射），按本节执行；但第 3 节分页语义、第 5 节 DTO 输出、以及安全/鉴权/脱敏等通用要求**完全适用且优先**，不得以芋道约定为由放宽。

### 6.1 URL 规则（强制）

```
/admin-api/<模块>/<业务>/<动作>     管理后台接口（controller.admin）
/app-api/<模块>/<业务>/<动作>       用户 App 接口（controller.app）
```

- 前缀由 `WebProperties` 固定：`/admin-api` 映射 `**.controller.admin.**`，`/app-api` 映射 `**.controller.app.**`
- Controller 上写 `@RequestMapping("/<模块>/<业务>")`，**不要**自己加 `/admin-api` 前缀（框架自动拼）
- 业务路径用 kebab-case：`/qtks/downtime-record`、`/system/user`

### 6.2 动作风格（芋道不是纯 RESTful）

芋道按**动作**命名而非资源 + HTTP 方法：

| 动作 | 方法 | 路径示例 |
|------|------|----------|
| 新增 | POST | `/create` |
| 更新 | **PUT** | `/update` |
| 删除单条 | DELETE | `/delete?id=1` |
| 批量删除 | DELETE | `/delete-list?ids=1,2` |
| 查询单条 | GET | `/get?id=1` |
| 查询列表 | GET | `/list?ids=1,2` |
| 分页查询 | GET | `/page` |
| 导出 Excel | GET | `/export-excel` |
| 状态变更 | PUT | `/update-status` |

- **更新接口统一用 `PUT`**（`@PutMapping("/update")`），禁止用 `POST /update`；与第 2 节 HTTP 方法语义一致（PUT = 更新）
- 历史代码里的 `@PostMapping("/update")` 属遗留，新增/改造时改为 `@PutMapping`；改造需同步前端请求方法
- 禁止在同一模块混用 RESTful（`PUT /users/{id}`）与芋道动作式

### 6.3 统一返回体

所有接口返回 `CommonResult<T>`，分页返回 `CommonResult<PageResult<T>>`：

```java
@GetMapping("/page")
public CommonResult<PageResult<DownTimeRecordRespVO>> getDownTimeRecordPage(@Valid DownTimeRecordPageReqVO pageReqVO) {
    PageResult<DownTimeRecordDO> pageResult = service.getDownTimeRecordPage(pageReqVO);
    return success(DownTimeRecordConvert.INSTANCE.convertPage(pageResult));
}
```

- 静态导入 `CommonResult.success`
- 分页请求 VO 继承 `PageParam`（`pageNo` 从 1 开始，`pageSize` 默认 10、最大 200）
- 分页响应固定 `PageResult{ total, list }`

### 6.4 参数传递

- 查询/删除类用 `@RequestParam`；新增/更新用 `@RequestBody @Valid`
- 所有请求 VO 必须加 `@Valid`，校验注解用 `javax.validation`（Spring Boot 2.x）
- 路径参数（`@PathVariable`）优先用于单条资源；芋道惯例多用 `@RequestParam("id")`，按模块内一致性选择
- 复杂查询条件封装成 `XxxPageReqVO extends PageParam`，不散落一堆 `@RequestParam`

### 6.5 权限注解（强制）

每个接口必须加 `@PreAuthorize`，权限串格式：

```
<模块>:<业务>:<动作>
如 system:user:create、qtks:downtime-record:update
```

- 权限串必须与菜单表 `system_menu.permission` 一致
- 查询类用 `:query`，新增 `:create`，更新 `:update`，删除 `:delete`，导出 `:export`
- 无需登录的接口（如登录、验证码）在 `application.yaml` 的 `yudao.security.permit-all-urls` 里配，**不要**用 `permitAll()`

### 6.6 接口文档注解（强制）

```java
@Tag(name = "管理后台 - 停机记录")
@RestController
@RequestMapping("/qtks/downtime-record")
@Validated
public class DownTimeRecordController {

    @PostMapping("/create")
    @Operation(summary = "登记停机记录")
    @PreAuthorize("@ss.hasPermission('qtks:downtime-record:create')")
    public CommonResult<Long> createDownTimeRecord(@Valid @RequestBody DownTimeRecordCreateReqVO createReqVO) { ... }
}
```

- 类上 `@Tag`、方法上 `@Operation(summary = "...")`，参数上 `@Parameter`
- 请求/响应 VO 字段用 `@Schema(description = "...", example = "...")`
- 芋道用 springdoc（Swagger 3 注解 `io.swagger.v3.oas.annotations.*`），**禁止**用 Swagger 2 的 `@Api` / `@ApiOperation`

### 6.7 敏感数据与脱敏

- 响应 VO 中手机号、身份证、银行卡、密码等字段用芋道脱敏注解：
  `@MobileDesensitize`、`@IdCardDesensitize`、`@BankCardDesensitize`、`@PasswordDesensitize` 等
- 禁止在 `RespVO` 中直接返回 `password`、`salt` 等敏感字段
- 导出 Excel 同样需要脱敏，用 `@ExcelProperty` + 脱敏注解组合

### 6.8 接口检查清单

- [ ] 路径为 `/<模块>/<业务>/<动作>`，未手写 `/admin-api` 前缀
- [ ] 更新接口用 `@PutMapping("/update")`，未用 `@PostMapping("/update")`
- [ ] 返回 `CommonResult<T>`，分页返回 `CommonResult<PageResult<T>>`
- [ ] 每个接口有 `@PreAuthorize("@ss.hasPermission('...')")`
- [ ] 有 `@Tag` + `@Operation`，VO 有 `@Schema`
- [ ] 请求 VO 加了 `@Valid`
- [ ] 敏感字段已脱敏，未返回 DO 实体
