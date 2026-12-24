# Golden Stalk 验收手册（AI审查工程师用）

> AI审查工程师默认只做静态代码审查；**收到协调器的「验收」指令后**才按本手册用 chrome-devtools MCP 实测、截图并写报告。AI审查工程师不改代码。

## 环境与约定

- 应用（本机唯一站点）：http://localhost:8080 ，API：http://127.0.0.1:3000 ，数据库：127.0.0.1:55432。
- **本机只有一个站点：前端 http://localhost:8080（http://127.0.0.1:8080 也可用）、API http://127.0.0.1:3000、数据库 55432。没有 8091 / 3011 / 8081 / 3001 站点，不要去探测或另起服务。** 站点由助手保持运行（重启：`powershell -ExecutionPolicy Bypass -File scripts\start-local.ps1`），直接验收即可。
- 用 chrome-devtools MCP 的**可见**浏览器窗口，视口固定 1280×900，不要 `--headless`。
- 页面与输入全用英文。**自然快检**：只在关键节点截图；`take_screenshot` 的 `filePath` 直接写 `D:/test/new/docs/test-report-assets/<名字>.png`（绝对路径，已加 `--workspace` 放行）；只拍视口（不要 `fullPage`）；成功一次就继续，不重试、不 `view_image` 复查。
- 只写 `docs/test-report.md` 和 `docs/test-report-assets/`；代码文件一律不改。

## 自然快检纪律（像真人，但不拖沓）

- **像顾客一样走**：从商品页开始：点 `Add to bag` → 点顶部购物袋 `Open shopping bag` → 在 `/cart` 点 `Continue to checkout` → 填表 → 点 `Place order & pay`。不要用地址栏直接跳 `/checkout`，不要跳过购物袋。
- **首屏不要停在空白页**：验收第一个浏览器调用用 `new_page(url=商品页)` 直接拉起 Edge 并载入，不要先 `list_pages`（会先出现 about:blank；模型在两次调用之间思考时，观众只看到白屏）。之后按 `new_page` 输出里的新 `pageId` 继续。
- 不刷新：**禁止对刚到页面 `navigate_page` `type:"reload"` / `ignoreCache:true`**。同一 URL 只导航一次，不来回刷。
- 省调用：点按钮用 `click` 并带 `includeSnapshot:true`；返回的 **Latest page snapshot** 就是新快照，直接从中取下一个 uid，不必再 `take_snapshot`。uid 以最新快照为准；只有异步等文案才 `wait_for`。
- **表单慢慢打字**：随包 MCP 的 `fill` / `fill_form` 已改成逐字输入（约 80 ms/字符；每个字段填完停 300 ms；10 个字段约 15 秒）。仍用 **一次** `fill_form`，按第 4 步快照的 uid 顺序填完整张表——**等这一次调用返回**（打字完成）再继续，别中途重复调用；不用 `evaluate_script` 填表或点击。输入时**当前字段**会显示 3px 淡蓝色框线（`#93c5fd`）+ 淡蓝光晕，该字段失焦（去填下一个字段或点按钮）后自动恢复；`fill_form` 返回时最后一个字段仍聚焦并保留高亮。断言直接看快照的可见文字。
- 截图只拍关键节点：`/checkout` 表单、填好后的表单、支付成功页；`take_screenshot` 一次成功就继续；不 `view_image`、不 `fullPage`、不重复截图、不刷新订单页。
- 不打开 DevTools UI；从 Studio 开始的全链路要读 `sessionStorage` 时才用一次 `evaluate_script`，不把它当演示动作。

## 主验收路径（本次修复：/checkout）— 自然快检

1. **第一个浏览器调用直接用 `new_page`**：`url` 填 http://localhost:8080/shop/crane-at-dawn（`background` 留默认 false）——它会在同一次调用里拉起可见 Edge 并把商品页直接打开，**不要先 `list_pages` 停在 about:blank**。从返回的 `## Pages` 读新页面的 `pageId`（通常 `2: ... [selected]`）；可顺手 `close_page` 关掉 `1: about:blank`。用新 `pageId` 调 `wait_for` 可见文字 `Add to bag` → 返回快照，确认商品标题 `Crane at Dawn`。
2. 点快照里的 `Add to bag` 按钮，**调用 `click` 时带 `includeSnapshot:true`**。返回快照顶部购物袋数字应为 `1`。
3. 点最新快照里的 link `Open shopping bag`（同样 `includeSnapshot:true`）。返回快照应显示 `Your bag`、`Crane at Dawn`、`Continue to checkout`。
4. 点最新快照里的 link `Continue to checkout`（同样 `includeSnapshot:true`）。返回快照应显示 `Place order & pay` 和下面的表单字段。
5. 直接阅读第 4 步返回的快照逐项核对（全部通过才 PASS）：
   - 显示 `Checkout` 标题；右栏有 `Order summary`，能读到商品名、数量、`Subtotal`、`Shipping`、`Total`。
   - 左栏直接显示原结算表单：联系信息、地址、支付三个部分；`Place order & pay` 按钮可见。
   - 快照文字里没有 `Product options are unavailable`、`Unable to load product options`、`Loading product options`、`Try Again`、`Specifications`，没有残留中文规格提示。
6. `take_screenshot` **一次**（只拍视口）存 `D:/test/new/docs/test-report-assets/04-checkout.png`。
7. 用 **一次** `fill_form`，按第 4 步快照的 uid 填这些 textbox（Country 已默认 `United States`，不动）。随包 MCP 会逐字慢打：80 ms/字符、每字段停 300 ms，整表约 15 秒；等这一调用返回再继续，别重复调用：
   - `Full name`：`Avery Stone`
   - `Email`：`acceptance+checkout@example.com`
   - `Street address`：`18 Gallery Lane`
   - `City`：`Portland`
   - `State or region`：`Oregon`
   - `Postal code`：`97205`
   - `Name on card`：`Avery Stone`
   - `Card number`：`4242 4242 4242 4242`
   - `Expiry (MM/YY)`：`12/30`
   - `CVC`：`123`
   - 可选字段 `Phone (optional)` / `Apartment, suite, etc. (optional)` 留空。
8. 逐字输入完成后（最后一个字段仍带淡蓝高亮框），`take_screenshot` **一次**存 `D:/test/new/docs/test-report-assets/05-checkout-filled.png`。
9. 点快照里的 `Place order & pay` 按钮；`wait_for` `Thank you — your order is confirmed.`（timeout 20000）。从返回快照读订单号、`Paid` 和总额，确认与 `Order summary` 的 Total 一致。
10. `take_screenshot` **一次**存 `D:/test/new/docs/test-report-assets/06-order-confirmed.png`（只拍视口）。到此为止：**不 reload 订单页、不刷新购物车**（顶部购物袋为 0 可从快照看到）。
11. 写 `docs/test-report.md`：PASS/FAIL、环境与时间、逐步实际结果、异常原文、截图清单。失败不要改代码修，记录后回报协调器。

## 可选：失败支付复测（本次不要求，除非协调器点名）

用拒付测试卡 `4000 0000 0000 0002`，应停在订单页并允许重新支付；不要把它当主验收成功。

## 全链路验收：从 Studio 开始（协调器说「从 Studio 开始」时）

### 生成页写入的数据（必查）

1. 第一个浏览器调用直接用 `new_page`（`url`: http://localhost:8080/studio），输入 `horse running on grassland`，点 `Weave the vision`，等结果出现（这步不截图）。
2. 生成成功后：第一张结果应显示 `Selected`。展开结果区下方默认折叠的 `Studio session data` 面板，应显示：
   - `wheatStrawImage`：当前选中结果的**图片地址**（网络地址，形如 `https://picsum.photos/seed/golden-stalk-<slug>/800/1000`，例如 `...golden-stalk-tiger-in-tall-grass...`）；
   - `wheatStrawPrompt`：提示词 `horse running on grassland`。
   展开面板后 **只截图一次**（包含结果区与已展开的面板）。
3. 核对两个 storage 值（AI审查工程师后台读取，**不打开 DevTools UI**）：用一次 `evaluate_script` 返回 `{ image: sessionStorage.getItem('wheatStrawImage'), prompt: sessionStorage.getItem('wheatStrawPrompt') }`，把返回值与页面 `Studio session data` 面板的显示对照，必须一致。

   **人工演示**才用 Console：打开浏览器开发者工具 → Console，在**下方 `>` 输入行**（**不是**上面的 Filter 筛选框）逐条输入并回车：

   ```js
   sessionStorage.getItem('wheatStrawImage')
   ```

   应返回选中图片的地址（字符串，如 `https://picsum.photos/seed/golden-stalk-tiger-in-tall-grass/800/1000`）。再输入：

   ```js
   sessionStorage.getItem('wheatStrawPrompt')
   ```

   应返回提示词 `horse running on grassland`。
4. 点另一张结果的 `Enlarge preview`：`Selected` 移到该结果；再用一次 `evaluate_script` 读这两个值：`wheatStrawImage` 应变成新选中图片的地址，`wheatStrawPrompt` 仍是 `horse running on grassland`（人工演示才在 Console 输入）。
5.（可选，默认跳过）刷新 `/studio`：展开 `Studio session data` 后仍显示这两个值。不为这个可选检查额外 reload。
6. 关掉预览弹层，回到结果卡点 `View the original work` 进入商品页。
7. 点 `Preview on your wall` 到上墙预览，切换一个房间或画框，截图一次（可选）。
8. 回到商品区点 `Add to bag`（`click` 带 `includeSnapshot:true`），再按上面的主验收第 3 步点 `Open shopping bag` 接着走（不要 reload）。

全链路须主验收与生成页数据检查全部通过才写 PASS；`Studio session data` 与 `evaluate_script`（或人工 Console）返回值不一致记为 FAIL。