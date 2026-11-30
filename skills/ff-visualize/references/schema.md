# 架构地图 JSON 字段规范与最小示例（ff-visualize）

## 字段约束速查

- **顶层必填**：`title`、`summary`、`snapshot`、`meta`（含 `lang`）、`layers`、`nodes`、`edges`、`flows`。
- **引用完整性**：`nodes[].layer` 必须存在于 `layers[].id`；`edges[].from` / `to` 必须存在于 `nodes[].id`；`flows[].steps[].edge` 必须存在于 `edges[].id`。
- **路径与标识**：`id` 仅含字母、数字与 `._-`；`path` 与 `ref` 使用仓库相对路径；禁止保留 `is_template_example: true`。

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
