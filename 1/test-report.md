# Golden Stalk 验收测试报告（/checkout 规格问题态恢复原结算表单）

## 结论

**通过** — /checkout 左栏直接渲染完整结算表单与 `Place order & pay`，无 Specifications 规格区、无 Product options are unavailable / Try Again；右栏 Order summary 常驻（Crane at Dawn ×1，Subtotal/Shipping/Total $680.00）；一次填表提交后跳转 `/order/GS-QFF9AM`，显示 Paid、Visa •••• 4242 · $680.00，购物袋归零；后台只读查库确认订单与支付、事件记录已落库。

## 测试版本与环境

- 被测文件：`client/src/pages/CheckoutPage/index.tsx`（9500 字节，LastWriteTime 2026-12-21 15:29:48）
- 测试时间：2026-12-21 15:32（Asia/Shanghai）
- 浏览器：chrome-devtools MCP 可见浏览器，视口约 1280×900
- 站点：前端 http://localhost:8080（Vite 开发服务器，运行进程 `vite --config vite.config.ts`）；API http://127.0.0.1:3000；数据库 127.0.0.1:55432 / goldenstalk
- 入口说明：本次运行中 8080 的 Vite 根为仓库根目录，`http://localhost:8080/` 与直接访问 `/shop/<slug>`、`/checkout` 返回 404，站内 `index.html` 位于 `/client/index.html`。因此首个浏览器调用打开 `http://localhost:8080/client/index.html`，由页面内 “Return to the gallery” 进入首页后全部用可见链接/按钮做客户端路由跳转（未用地址栏直跳任何业务页，未刷新页面）。

## 逐步操作记录

1. `new_page` 打开 `http://localhost:8080/client/index.html`，页面显示 404 墙面，点击 “Return to the gallery” 进入首页（GOLDEN STALK 首屏正常渲染）。
2. 点顶栏 `Shop` → `/shop`，列表加载 10 件作品；关闭首次来源问卷（Dismiss）。
3. 点 `View Crane at Dawn` → `/shop/crane-at-dawn`；点 `Add to bag`，顶栏 Bag 由 0 变为 1，出现 “Added to your bag · Crane at Dawn — 1 work”。
4. 点顶栏 `Open shopping bag` → `/cart`，显示 `Your bag`、Crane at Dawn $680.00、`Continue to checkout`。
5. 点 `Continue to checkout` → `/checkout`；左栏 Contact / Shipping address / Payment 三段与 `Place order & pay` 直接可见，右栏 `Order summary` 直接可见。截图 1。
6. 在 `/checkout` 用一次 `fill_form` 填 Contact / Address / Payment（Country 保持默认 United States，测试卡 4242 4242 4242 4242，有效期 12/28，CVC 123）。截图 2。
7. 点 `Place order & pay`，按钮进入 `Processing payment…` 禁用态，随后跳转 `/order/GS-QFF9AM`。截图 3。

## 断言结果

| # | 断言 | 实际值 | 结果 |
|---|---|---|---|
| 1 | 结算页左栏直接出现完整表单（Contact / Shipping address / Payment） | 三段字段齐全，立即可见 | 通过 |
| 2 | `Place order & pay` 立即可见且可点击 | 存在并在提交时进入 Processing 禁用态 | 通过 |
| 3 | 无 Specifications 规格区 | 页面快照无 `Specifications` 标题、无规格选项区 | 通过 |
| 4 | 无 `Product options are unavailable` / `Try Again` / 加载或错误三态 | 快照中均不存在 | 通过 |
| 5 | 右栏 CheckoutSummary 常驻 | `Order summary` 显示 Crane at Dawn、1 × $680.00、Subtotal $680.00、Shipping Complimentary、Total $680.00 | 通过 |
| 6 | 提交后落到订单/成功页并显示订单号 | URL `/order/GS-QFF9AM`，标题 `Thank you — your order is confirmed.`，`ORDER GS-QFF9AM` | 通过 |
| 7 | 支付状态与卡片信息 | 徽标 `Paid`；Payment 区 Visa •••• 4242，Ref `PAY-E4A8174D28E4`，Paid Dec 21, 2026 · 15:32 | 通过 |
| 8 | 购物袋已清空 | 顶栏 Bag 显示 0 | 通过 |
| 9 | 订单进度时间线 | Order placed → Payment confirmed → Atelier preparing（当前阶段） | 通过 |
| 10 | 后端只读核对：订单 | `shop_order` GS-QFF9AM：status=paid、payment_status=paid、fulfillment_status=unfulfilled、total_cents=68000、currency=USD、is_demo=false、paid_at=2026-12-21T07:32:51Z | 通过 |
| 11 | 后端只读核对：订单明细 | `order_item`：Crane at Dawn / crane-at-dawn，qty 1，unit_price_cents 68000，line_total_cents 68000 | 通过 |
| 12 | 后端只读核对：支付记录 | `payment`：status=succeeded、amount_cents=68000、method=card、card_brand=Visa、card_last4=4242、transaction_ref=PAY-E4A8174D28E4（未存完整卡号） | 通过 |
| 13 | 后端只读核对：事件时间线 | `order_event`：order_placed、payment_confirmed 各一条，时间 2026-12-21T07:32:51Z | 通过 |

关键数据：订单号 `GS-QFF9AM`；支付参考号 `PAY-E4A8174D28E4`；卡 Visa 尾号 4242；金额 $680.00；客户邮箱 acceptance+checkout@example.com。

## 关键截图

- `D:\test\new\docs\test-report-assets\checkout-restore-11-checkout-form.png`（/checkout 原结算表单 + 右栏 Order summary，提交前）
- `D:\test\new\docs\test-report-assets\checkout-restore-12-checkout-filled.png`（一次 fill_form 填好后的表单）
- `D:\test\new\docs\test-report-assets\checkout-restore-13-order-paid.png`（支付成功 / 订单确认页 GS-QFF9AM）

## 遗留问题

- 8080 的 Vite 开发服务器根目录指向仓库根，`/`、`/shop/*`、`/checkout` 等业务路径直接访问返回 404，只能从 `/client/index.html` 进入后靠客户端路由浏览；若需按 `http(s)://<base>/shop/<slug>` 直接打开，应把 Vite root 设为 `client`（本次未改任何代码或启动配置）。
- 未覆盖：拒付卡（4000 0000 0000 0002）失败分支、后台订单流转与发货/签收、移动端 375px 视口实测。
- 本次未做 reload 验证（对直达路径会 404，且验收纪律要求不刷新）。