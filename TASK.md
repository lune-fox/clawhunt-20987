# 任务说明：Laravel + Vue 跨端适配——同一套订单接口服务桌面 Web 与移动 H5

## 背景（虚构业务）

一家虚构的文具批发商「青禾文具」已有订单系统：桌面端客服用 Web 后台查单、改状态，
外勤人员用手机 H5 录单。两端共用同一套 Laravel API，Vue 前端分桌面/移动两个视图。
本期需求：在**不破坏已有功能**（健康检查、订单详情）的前提下，补齐订单列表筛选、
录单提交与状态流转，并让桌面与移动两端都接上同一套接口。

## 初始 workspace 已有什么

- `workspace/backend/`：Laravel 风格源码（`routes/api.php`、`OrderController`、`Order` 模型、种子数据），
  核心方法留了 `TODO`。
- `workspace/frontend/`：Vue 单文件组件（桌面表格视图、移动卡片视图）与 `src/api/orders.js`，
  筛选/提交处理留了 `TODO`；另有可直接打开的 `pages/desktop.html`、`pages/mobile.html`。
- `workspace/server/`：零第三方依赖的 Node 运行层，镜像 Laravel 路由与控制器语义，
  用于无 PHP/Composer 环境下独立启动复现（`node server/server.js`）。
  业务逻辑集中在 `server/order-service.js`，初始版核心函数未实现（返回 501），
  已有功能（`GET /api/health`、`GET /api/orders/:id`）可正常工作——这是回归基线。

## 要实现什么

### 1. 订单列表 `GET /api/orders`
- 查询参数：`status`（可选，精确匹配）、`keyword`（可选，匹配客户名或订单号，不区分大小写）、
  `page`（默认 1）、`per_page`（默认 10，上限 50）。
- 按 `created_at` 倒序；响应 `{data, total, page, per_page, total_pages}`。
- 非法 `status` 返回 422。

### 2. 录单 `POST /api/orders`
- 请求体 `{customer, channel: "desktop"|"mobile", items: [{name, qty, price_cents}]}`。
- 校验：customer 非空；channel 只能是 desktop/mobile；items 非空数组；
  每项 name 非空、qty 为 ≥1 整数、price_cents 为 ≥0 整数。校验失败 422 并给出字段错误。
- 服务端计算 `total_cents = Σ qty × price_cents`（不信任客户端传的总价）；
  新订单 `status="pending"`，生成唯一 `id` 与订单号 `code`，返回 201 与完整订单。

### 3. 状态流转 `PATCH /api/orders/:id/status`
- 请求体 `{status}`。合法流转：`pending→paid→shipped→delivered`，`pending→cancelled`。
- 订单不存在 404；未知状态或非法流转 422。

### 4. 跨端页面
- 桌面页 `/`：表格布局（`data-layout="desktop"`），含状态筛选与录单表单，调用上述接口。
- 移动页 `/m`：卡片布局（`data-layout="mobile"`），含 viewport meta、触控友好的筛选与录单，
  调用同一套接口；两端录入的订单在另一端列表中可见（同一数据源）。
- Vue 组件与 PHP 控制器同步补齐同等逻辑（与 Node 运行层语义一致）。

### 5. 回归要求
- `GET /api/health` 与 `GET /api/orders/:id`（含不存在时 404）行为不变。
- 多轮反馈修改时不得删除已有功能。

## 验收方式

运行 `node verifier/verify.js solution`（或指向考生 workspace）：
verifier 独立启动服务，用多组数据逐项断言接口正确性、校验、状态流转、
两端页面标记、回归与基本性能，输出逐项 PASS/FAIL 并以退出码表示总结果。
只断言行为，不断言实现方式；任何正确实现均可通过，硬编码种子数据会在
新建订单与组合筛选检查中失败。
