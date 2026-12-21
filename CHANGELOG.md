# zentao-mini CHANGELOG

## [v1.10.0] — 2026-12-21

### 新功能：session + JSON 认证模式与全实体 CRUD

- 新增 `SessionTransport`：走 `/user-login.html` PHP 会话登录 + `*.json` 数据端点，
  支持禁用 REST API 的禅道实例（如麒麟 pm.kylin.com），与既有 Token 模式并存
  - 支持 kydc SSO 域（密码明文）与 local 域（md5 混淆）
  - 认证失败检测（HTTP 200 + `data.locate` 指向登录页）、cookie jar、
    30s 登录限流与 re-login 重试
  - 前端初始化引导新增账号密码登录表单（双 tab：登录 / 加密文件上传）
- 全实体读取（token + session 双模式）：补齐 `builds` / `efforts` / `timelog`，
  新增 `cases` / `plans` / `programs` / `releases` / `testtasks` / `tickets` / `feedbacks`
  7 类实体（wrapper + service + handler + route + VO + 前端 API + 浏览页）
- 全实体写操作：bug/task/story/plan/case/ticket/feedback/product/project/program/
  execution/build/user 的 create/update/delete 与状态流转（resolve/close/start/
  finish/activate 等）；新增 `WriteHandler` 与 60+ 写路由，Bug/Task 详情页加写操作按钮
- 策略模式：同一 Client 内 `mode` 字段 + 并行 session 传输层，公开方法签名不变
- 测试：13 个脱敏 testdata 样本 + 12 个单元测试（映射 / 分页 / parseCaseID）+
  加密落盘往返测试 + env 门控的 pm.kylin.com 实时集成测试

### 修复

- 产品/项目联动（ProductSelector）重写：加载态反馈、禁用原因提示、
  外部 product 变化时重新拉取项目、清空兜底、避免 onMounted 冗余全量项目请求

### 依赖与构建

- 升级 `klauspost/compress` v1.20.1 → v1.20.4（修复高危告警 GHSA-fpmh-frq8-7rj8）
- 升级 `imroc/req` v3.61.0（移除 quic-go/qpack replace 兼容）
- 2026-12-20 三方依赖全量升级到最新
- oekit 依赖地板追平至 `github.com/oekit/pkg@v0.85.0`；
  pkg 地板 v0.61.5 → v0.84.0（locallock 单进程 Locker）
- dompurify / npm_and_yarn 依赖升级
- 忽略 `.video_agent` 工具工作目录

## [v1.9.0] — 2026-11-13

### 兼容清理：StdioTransport.Start() 退役

删除 `StdioTransport.Start()`（后台 goroutine 启动 stdio 监听的旧用法，
与 zentao-max v0.10.0 同口径）。库外部如有直接调用 `Start()` 的集成方，
改用 `Run(ctx)`（自行放 goroutine 即后台语义）。

配套接线调整（对外行为不变）：

- `Run(ctx)` 不再隐式调用 `SetTransport(TransportStdio)`，只负责监听
- 独立 stdio 入口（`cmd/mcp`）启动时自行 `SetTransport(TransportStdio)`
- both 模式的 HTTP 入口改为 `go transport.Run(ctx)` 启动后台 stdio 监听，
  传输模式仍标记 http（与 MCPModeManager「由启动入口单独指定」的设计一致）
