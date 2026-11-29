# CBCOJ HTTP API 参考

> **文档声明：**由于作者精力不足，目前文档由 AI 根据源代码生成，内容可能存在遗漏或与实际站点有所出入；请以当前发行版本为准。

本文只描述当前网站公开的 HTTP API。它不包含任何闭源服务、评测流程或数据存储的内部实现说明。当前版本没有统一的 `/v1` 前缀，API 路径都位于 `/api` 下。

> **兼容性提示：**旧文档中以 `/login`、`/recordlist`、`/newdisc` 等为主的接口属于旧版协议，不能据此推断当前服务支持这些 API。本文末尾列出若干已废弃或尚未实现的接口。

## 1. 通用约定

### 请求与响应

- 成功响应通常为 JSON，格式为 `{"status":"Y", ...}`。
- API 失败通常为 `{"status":"N","error":"..."}`。注册状态查询另有 `P`、`V` 等状态，详见注册接口。
- HTTP 状态码与 JSON `status` 字段是两个独立信息；客户端应同时检查 HTTP 状态和响应体。
- JSON 和 URL 编码请求体上限为 128 KiB。普通表单接口也应保持在此限制内；题目数据 ZIP 上传使用独立限制。
- 可接受的请求体类型取决于接口：JSON、`application/x-www-form-urlencoded` 或 `multipart/form-data`。上传接口必须使用 multipart。
- 查询参数和路径参数按 UTF-8 URL 编码。整数 ID 应使用十进制，不要传入 `NaN`、小数或空字符串。

典型错误：

| HTTP 状态 | 常见含义 |
|---|---|
| 400 | 参数、数据格式或上传内容无效 |
| 401 | 请求需要登录 |
| 403 | 权限不足、来源不受信任或 CSRF 校验失败 |
| 404 | 路由或目标资源不存在 |
| 410 | 接口已永久停用 |
| 413 | 请求体超过限制 |
| 429 | 触发请求频率限制 |
| 500 | 前端内部错误 |
| 501 | 路由存在，但功能尚未实现 |
| 502/503 | 接口所依赖的服务暂不可用 |

实际接口可能映射到上述状态中的不同子集。错误文本为诊断信息，不应作为稳定机器协议。

### 身份验证与权限

浏览器登录后使用 `user_cookie` 会话 Cookie。API 客户端不得把 Cookie 写入 URL 或公开日志。

除明确标注为公开的接口外，请求需携带有效会话。修改请求（`POST`、`PUT`、`PATCH`、`DELETE`）还必须：

1. 来自可信 `Origin` 或 `Referer`；
2. 携带 `X-CSRF-Token`，其值与 `__Host-csrf_token` Cookie 匹配。

当前 CORS 允许的公开站点为 `https://oj.lzj-blog.top` 和 `https://cbcoj.dpdns.org`。修改请求的来源校验还接受本地/私有网络地址；这不意味着这些地址都在 CORS allowlist 中。CSRF Cookie 为 JavaScript 可读的签名 token；会话 Cookie 为 `HttpOnly`。两者均要求 HTTPS。非浏览器客户端应按部署的可信来源策略实现请求，不要关闭校验来绕过 403。

本文权限标签：

| 标签 | 含义 |
|---|---|
| 公开 | 无需登录。 |
| 可选登录 | 匿名可调用；部分参数或数据需要登录。 |
| 登录 | 需要有效会话。 |
| `can_submit_code` | 需要登录且有提交权限。 |
| `can_manage_problems` | 题目管理权限。 |
| `can_manage_articles` | 文章管理权限。 |
| `can_manage_users` | 用户管理权限。 |
| 超级管理员 | 仅 `superadmin`。 |

超级管理员可获得全部管理权限。其他权限由站点账户设置决定；不能仅凭 API 路径推断某个账户是否获准调用。

## 2. 登录、会话和账户

### 请求登录挑战

`GET /api/login?username=<username>` — **公开**

| 输入 | 约束 |
|---|---|
| `username` | 字符串，1–100 字符。 |

成功响应示例：

```json
{"status":"Y","nonce":"...","uid":123,"expiresIn":...}
```

同一用户名每 10 秒窗口限一次挑战请求；触发限制时返回 429。无效用户名返回 400。未知用户名也会返回随机 UID，以降低账户枚举风险。

### 使用挑战登录

`POST /api/login` — **公开**

请求体 JSON 或表单字段：

| 字段 | 约束 |
|---|---|
| `username` | 1–100 字符。 |
| `nonce` | 3–80 字符。 |
| `argonval` | Base64 字符串，40–60 字符，解码后必须恰为 32 字节。 |

网页先获取 nonce，再在客户端计算密码证明并提交。成功响应为 `{"status":"Y"}`，同时设置 `user_cookie` 会话 Cookie。无效挑战或凭据返回 `status:"N"`。

### 退出登录、验证会话

| 方法与路径 | 权限 | 输入 | 成功响应 |
|---|---|---|---|
| `POST /api/logout` | 公开 | 无 | `{"status":"Y"}`；清除会话及 CSRF Cookie。 |
| `GET /api/verifycookie` | 可选登录 | 无 | 有效会话 `{"status":"Y"}`；无会话 `{"status":"N"}`。 |
| `GET /api/mypermissions` | 登录 | 无 | `{"status":"Y","permissions":{...}}`。 |

### 查询简要用户资料

`GET /api/getinfoshort?key=<key>` — **公开**，`key=me` 时需要登录

- `key=me` 返回当前用户信息。
- 也可传 1–200 字符的 UID 或用户名标识。
- 成功响应字段包括 `uid`、`username`、`pubcode`、`slogan`、`role`、`badge`、`name_color`。
- 找不到用户或发生服务错误时返回 `status:"N"` 和 `error`。

### 更新账户简要资料

`POST /api/updinfoshort` — **登录**

支持 JSON、URL 编码表单或 multipart 表单。字段可选：

| 字段 | 约束 |
|---|---|
| `usrname` | 1–100 字符。 |
| `publiccode` | `yes` 或 `no`。 |
| `slogan` | 0–200 字符。 |
| `old_argonval`、`new_argonval` | 修改密码时成对提供；各为 Base64 且解码为 32 字节。 |

成功响应为 `{"status":"Y"}`；参数无效或请求未获准时返回 `status:"N"`。

## 3. 注册

注册流程需要额外的验证服务支持；该服务未启用时，相关接口可能返回 503。

### 生成注册验证 token

`POST /api/genregtoken` — **公开**

JSON 请求体：

| 字段 | 约束 |
|---|---|
| `username` | 1–16 个 ASCII 字母或数字，且至少包含一个字母。 |
| `lguid` | Luogu 用户 ID，1–`2^23-1`。 |

同一 IP 每分钟限一次。成功响应示例：

```json
{"status":"Y","token":"...","code":"...","recipientUid":123}
```

其他响应：400 表示参数错误；429 表示频率限制；502/503 表示注册流程暂不可用。

### 设置注册密码

`POST /api/setregpassword` — **公开**

JSON 请求体：

| 字段 | 约束 |
|---|---|
| `token` | 64 个小写十六进制字符。 |
| `argonval` | Base64 字符串，解码后恰为 32 字节。 |

完成后返回 `{"status":"Y"}`；注册流程暂不可用时返回相应错误。重复完成的请求可能返回成功。

### 查询注册验证状态

`POST /api/verifycode` — **公开**

请求体包含 64 位小写十六进制 `token`。状态字段表示：

| 返回 `status` | 状态 |
|---|---|
| `P` | `PENDING`，等待验证。 |
| `N` | `FAILED`，验证失败。 |
| `Y` | `COMPLETED`，注册流程完成。 |
| `V` | `VERIFIED`，验证成功；另返回 `accountUid`。 |

## 4. 代码提交与题解文章

### 提交代码

`POST /api/submit` — **登录 + `can_submit_code`**

接收 JSON 或非文件表单，最大请求体 128 KiB。

| 字段 | 约束 |
|---|---|
| `id` | 正整数，最大 2,147,483,647；表示题目 ID。 |
| `code` | 非空 Base64，解码内容必须是有效 UTF-8。 |
| `language` | 1–20 字符；`C++14`、`C++17`、`C++20`、`C++23`、`C++26`，可带 `-O2` 或 `-O3`。 |

成功响应：`{"status":"Y","rid":123}`。参数错误、权限拒绝或服务暂不可用时返回错误状态及说明。

### 文章列表与详情

| 方法与路径 | 权限 | 输入 | 成功响应 |
|---|---|---|---|
| `GET /api/articles` | 登录 | `page` 正整数，默认 1；`page_size` 1–50，默认 20；`scope=recent\|archive`；可选 `pid` 0–131071（仅近期范围使用）。 | `{"status":"Y","articles":[...],"page":...,"total":...,"total_pages":...}` |
| `GET /api/articles/:id` | 登录 | 文章 ID：1–`0xFFFFFF`。 | `{"status":"Y","article":{...}}`，文章字段包括 ID、标题、类型、公开状态、题目关联、作者、更新时间和正文。 |
| `GET /api/problems/:id/solutions` | 登录 | 题目 ID：1–131071。 | `{"status":"Y","solutions":[...]}` |

无效分页、范围或 ID 返回 400；资源不存在或依赖服务不可用时返回相应错误。

### 创建和维护文章

以下接口均要求 `can_manage_articles`。创建与更新使用 JSON：

| 字段 | 约束 |
|---|---|
| `title` | 1–200 字符/字节限制，不能包含换行。 |
| `type` | `solution` 或 `other`。 |
| `is_public` | JSON 布尔值。 |
| `content` | UTF-8 正文不超过 100,000 字节。 |
| `problem_id` | `solution` 必填，1–131071；`other` 必须省略或为空/null/0。 |

| 方法与路径 | 行为 | 成功响应 |
|---|---|---|
| `POST /api/articles` | 创建文章。 | `{"status":"Y","id":...}` |
| `PUT /api/articles/:id` | 更新文章。 | `{"status":"Y","id":...}` |
| `POST /api/articles/:id/archive` | 归档文章。 | `{"status":"Y","id":...}` |
| `DELETE /api/articles/:id` | 删除文章。 | `{"status":"Y","id":...}` |

文章 ID 必须在 1–`0xFFFFFF` 范围内。参数错误返回 400；权限、资源或依赖服务错误按相应状态返回。

## 5. 管理题目与数据

所有以下题目管理接口要求 `can_manage_problems`。

### 查询题目

| 方法与路径 | 输入 | 成功响应 |
|---|---|---|
| `GET /api/problems?page=&limit=` | 可选正整数；无效值使用 `page=1`、`limit=20`。 | `{"status":"Y","total":...,"problems":[...],"page":...,"totalPages":...}` |
| `GET /api/problems/all` | 无 | `{"status":"Y","problems":[{"id":...,"title":"..."}]}` |
| `GET /api/problem/:id` | 题目 ID：1–2,147,483,647。 | `{"status":"Y", ...problem, "edit_url":"..."}` |

### 创建和编辑题目

`POST /api/problem/new` 创建题目。必需字段：`title`（1–200 字符）及非空 `description`。服务先分配一个默认关闭的题目 ID，再保存题目信息；成功返回 `{"status":"Y","id":...}`。

`POST /api/problem/edit/:id` 可提交以下字段：`title`、`difficulty`、`background`、`description`、`inputfmt`、`outputfmt`、`hint`、`sample`、`timelimit`、`memorylimit`、`opened`。`sample` 可为数组或 JSON 字符串；时间/内存限制必须为正数；`opened` 可为布尔值、`1`/`0` 或 `open`/`closed`。

成功响应为 `{"status":"Y"}`。不存在题目返回 404；无效输入返回 400。`DELETE /api/problem/:id` 的路由目前返回 501，不支持通过该接口删除题目。

### 上传题目数据 ZIP

`POST /api/problem/:id/upload-data` — **登录 + `can_manage_problems`**

- `multipart/form-data`，文件字段名为 `file`，只允许一个 ZIP 文件。
- ZIP 文件最大 50 MiB；解压总量最大 256 MiB；单个文件最大 64 MiB；最多 2,000 个条目。
- 上传包必须符合当前发行版提供的题目数据包规范。此处不描述评测数据格式或评测器内部约定。

成功响应示例：

```json
{"status":"Y","message":"Upload finished","data_path":"problem/123","file_count":4}
```

上传格式或文件错误返回 400；上传依赖服务暂不可用时返回相应错误。临时上传文件会在请求完成后清理。

## 6. 管理用户与权限

| 方法与路径 | 权限 | 输入 | 成功响应 |
|---|---|---|---|
| `GET /api/users?page=` | `can_manage_users` | 页码为正整数；无效值默认为 1；每页固定 10 条。 | `{"status":"Y","users":[...],"total":...,"page":...,"limit":10,"totalPages":...}` |
| `GET /api/user/:id` | `can_manage_users` | 用户 ID：0–2,147,483,647。 | `{"status":"Y","user":{"id":...,"username":"...","role":"...","badge":"...","name_color":"...","permissions":{...}}}` |
| `POST /api/user/:id/badge` | 管理员；仅能更新自己的徽章 | `badge`、`name_color`；值转为字符串，null 视为空字符串。 | `{"status":"Y"}` |
| `POST /api/user/:id/adjperm` | `can_manage_users` | `permission` 只能是 `no-submit`、`no-discussion`、`no-chat`、`no-view-record`、`no-open-record`；`value` 为 `0`/`1`/`true`/`false`。 | `{"status":"Y"}` |
| `POST /api/user/:id/adjadmin` | 超级管理员 | `permission` 为 `user`、`problem`、`contest`、`chat`、`article` 之一；`value` 为 `0`/`1`/`true`/`false`。 | `{"status":"Y"}` |
| `POST /api/user/:id/ban` | 超级管理员 | `permission=LOCK_USER_BANNED`；`value` 为 `0`/`1`/`true`/`false`。 | `{"status":"Y"}` |

查询不到用户返回 404；无效权限或值返回 400；未授权返回 403。

### 注册验证设置

| 方法与路径 | 权限 | 输入/输出 |
|---|---|---|
| `GET /api/registration-verifier` | 超级管理员 | 返回当前外部验证账户编号：`{"status":"Y","uid":...}`。 |
| `POST /api/registration-verifier` | 超级管理员 | JSON `uid`：1–`2^23-1`；成功返回 `{"status":"Y","uid":...}`。 |

此接口用于站点管理员维护注册验证设置；请按站点实际启用的注册方式填写。

## 7. 头像接口状态

| 方法与路径 | 权限 | 当前行为 |
|---|---|---|
| `GET /api/avatar/:username` | 公开 | 返回 80×80 SVG 占位头像，图案基于用户名首字符。 |
| `POST /api/upload-avatar` | — | 返回 410；头像文件上传已停用。 |
| `GET /api/avatar-url/:username` | 登录 | 返回 501，读取头像 URL 的服务端实现尚未完成。 |
| `POST /api/avatar-url` | 登录 | 只接受空字符串（清除）或不含凭据的 HTTP(S) URL（最多 512 字符），但保存操作目前返回 501。 |

## 8. 已废弃、未实现或不应依赖的 API

未注册路由统一返回 404 JSON：`{"status":"N","error":"Route not found"}`。具有显式占位处理器的接口则返回 501 或 410。

| 路径/功能 | 当前状态 |
|---|---|
| `GET /api/recordlist`、`GET /api/record` | 无服务端路由；请使用网页提交记录页面，不要依赖旧 JSON 结构。 |
| `GET /api/getdisclist`、`POST /api/newdisc`、`POST /api/postdisc` | 无服务端路由；讨论功能未接通。 |
| `/api/chat*`、`/api/message*` | 未实现。 |
| `/api/contests...` | 管理界面可能调用，但服务端比赛路由未实现。 |
| `/api/profile...`、`/api/statistics` | 未实现为独立 API；个人主页路由本身也不完整。 |
| `/api/logs`、`/api/banned-ips`、`/api/ban-ip`、`/api/clear-ip-logs` | 管理面板接口未实现。 |
| `DELETE /api/problem/:id` | 路由存在但返回 501。 |
| `/api/article/:id`、`/api/article/new`、`/api/article/edit/:id` 旧式管理包装路由 | 返回 501；请使用 `/api/articles...` 系列。 |
| `POST /api/user/:id/reset-password` | 返回 501。 |

## 9. 接口范围

本文仅记录网站公开的 HTTP 接口及其输入、输出与权限要求。闭源服务的配置格式、通信方式、评测规则、数据结构和内部运维细节不属于本 API 参考范围。关于公开组件的启动方式，请见[启动与运维手册](./Startup.md)。
