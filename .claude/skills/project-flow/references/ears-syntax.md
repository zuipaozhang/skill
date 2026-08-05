# EARS 需求格式参考

> EARS = Easy Approach to Requirements Syntax
> 来源：jeffallan/claude-skills 的 Feature Forge skill

## 四种句式

| 类型 | 句式模板 | 适用场景 | 示例 |
|------|----------|----------|------|
| **普适型 (Ubiquitous)** | The `<system>` shall `<action>`. | 系统始终适用的行为 | The system shall require authentication for all write operations. |
| **事件驱动型 (Event-driven)** | When `<trigger>`, the `<system>` shall `<response>`. | 特定事件触发系统响应 | When a user submits an order, the system shall send a confirmation email within 5 seconds. |
| **状态驱动型 (State-driven)** | While `<state>`, the `<system>` shall `<action>`. | 系统在特定状态下的行为 | While in maintenance mode, the system shall reject all write operations and display a "system maintenance" message. |
| **条件型 (Optional)** | Where `<feature>` is supported, the `<system>` shall `<action>`. | 可选功能被启用时的行为 | Where two-factor authentication is enabled, the system shall require a valid 2FA code during login. |

## 中文语境改写（推荐给非技术 PRD 使用）

对于中文 PRD 文档，EARS 可改写为：

- **系统应** `<行为>`（无处不在的行为）
- **当** `<触发条件>` **时，系统应** `<响应>`（事件驱动）
- **在** `<状态>` **期间，系统应** `<行为>`（状态驱动）
- **若启用了** `<功能>`**，系统应** `<行为>`（条件型）

## 为什么用 EARS

- **消除模糊** — "系统应该快" → "When a user submits a search query, the system shall return results within 500ms."
- **可测试** — 每个 EARS 需求可以直接转换成测试用例
- **Agent 友好** — 结构化的需求让 Agent 无需猜测"快到什么程度"

## 示例：电商购物车的需求改写

| 模糊需求 | EARS 改写 |
|----------|-----------|
| "购物车要能加商品" | When a logged-in user clicks "Add to Cart" on a product with available stock, the system shall add the item to their cart and show a confirmation with the updated cart count. |
| "库存不足要有提示" | When the requested quantity exceeds available stock, the system shall display "仅剩 X 件" and disable the quantity selector at the available maximum. |
| "购物车价格要实时更新" | While items are in the cart, the system shall recalculate the total price whenever quantity changes, displaying the updated total within 200ms. |
