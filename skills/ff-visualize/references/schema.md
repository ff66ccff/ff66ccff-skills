# 架构地图 JSON 字段规范与最小示例（ff-visualize）

## 硬性校验约束（与 `map-template.html` 运行时严格对齐）

- **严格字段白名单（严禁新增额外字段）**：以下各层级均启用白名单校验，**出现任何未列出的字段都会触发致命错误并中止页面渲染**。
- **顶层字段**：必填 `title`、`summary`、`snapshot`（均为非空字符串）以及 `layers`、`nodes`、`edges`、`flows`（均为非空数组）；可选 `meta`（对象）。
- **`meta` 允许字段**：`lang`（**仅限 `"en"` 或 `"zh-CN"`**；省略时默认英文界面，**中文交付物必须显式写 `"zh-CN"`**）、`is_template_example`（布尔值，交付时**必须删除或省略**）。
- **各数组元素允许字段**：
  - `layers[]`：必填 `id`、`name`；
  - `nodes[]`：必填 `id`、`name`、`layer`、`role`、`path`（仓库相对路径，禁止绝对路径）；可选字符串 `interfaces`、`state`；
  - `edges[]`：必填 `id`、`from`、`to`、`label`（建议 ≤ 24 字）；
  - `flows[]`：必填 `id`、`name`、`steps`（非空数组）；可选字符串 `trigger`；
  - `flows[].steps[]`：必填 `edge`、`input`、`process`、`output`；可选字符串 `ref`。
- **标识与引用完整性**：
  - 所有 `id` 必须匹配 `^[a-zA-Z0-9][a-zA-Z0-9._-]*$`（**必须以字母或数字开头**，且同层级唯一）；
  - `nodes[].layer` 必须存在于 `layers[].id`；`edges[].from` / `to` 必须存在于 `nodes[].id`；`flows[].steps[].edge` 必须存在于 `edges[].id`。

## 最小可运行示例

```json
{
  "title": "订单核心子系统架构地图",
  "summary": "自顶向下展示入口路由与编排服务的模块拓扑及下单主数据流（真实项目建议扩展为 3–5 层、4–24 个模块）。",
  "snapshot": "main @ 2026-11-29",
  "meta": { "lang": "zh-CN" },
  "layers": [
    { "id": "entry", "name": "入口与交互层" },
    { "id": "service", "name": "应用编排层" }
  ],
  "nodes": [
    {
      "id": "mod-api", "name": "OrderHandler", "layer": "entry",
      "role": "解析请求并校验鉴权上下文", "path": "src/entry/orderHandler.ts",
      "interfaces": "createOrder(req) -> OrderDTO", "state": "无状态"
    },
    {
      "id": "mod-svc", "name": "OrderService", "layer": "service",
      "role": "编排幂等校验、库存预占与持久化事务", "path": "src/service/orderService.ts",
      "interfaces": "placeOrder(cmd) -> OrderId", "state": "幂等键缓存"
    }
  ],
  "edges": [
    { "id": "e1", "from": "mod-api", "to": "mod-svc", "label": "提交下单命令" }
  ],
  "flows": [
    {
      "id": "flow-create", "name": "创建订单主流程", "trigger": "POST /api/orders",
      "steps": [
        {
          "edge": "e1", "input": "CreateOrderDTO", "process": "校验参数并构造领域下单命令",
          "output": "PlaceOrderCmd -> OrderId", "ref": "src/entry/orderHandler.ts#createOrder"
        }
      ]
    }
  ]
}
```
