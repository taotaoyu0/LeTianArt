# Golden Stalk × Orca 团队演示操作卡

> 问题：结算页 `/checkout` 规格不可用（问题复现态）· 团队：`goldenstalk`（Ensemble，`delegation`，中文）

## 演示前 30 秒

- 打开 http://localhost:8080/shop/crane-at-dawn ，点一次 `Add to bag`，再打开 http://localhost:8080/checkout ，确认还显示 `Product options are unavailable`。
- 服务：本机只有一个站点，前端 **http://localhost:8080**（`http://127.0.0.1:8080` 也可用）、API **127.0.0.1:3000**、数据库 55432。站点已由助手保持运行；万一没起，在普通 PowerShell 运行 `powershell -ExecutionPolicy Bypass -File scripts\start-local.ps1` 即可（会顺带预热页面），不要去找 8091/3011/8081/3001。
- Orca 项目是 `new`（`D:\test\new`）；Ensemble 面板 → 开始 → 团队 `goldenstalk` → 委派 → 开始。
- 如果上一场演示已把页面修好，先恢复问题态：`powershell -ExecutionPolicy Bypass -File scripts\restore-problem-state.ps1`。
- 问题说明与后台口径：`docs/checkout-restore-task.md`；AI审查工程师验收清单：`docs/acceptance.md`。

## 三句短话

**1. 预热（新会话第一次发）**

> 只读预热：各角色读自己的相关文件，一句话复述职责，只读不改。

**2. 派单（自然口语，约 15～20 秒）**

> 结算页现在一直提示 Product options are unavailable，点 Try Again 也只是重新请求同一批空数据，左边的结算表单都出不来，没法下单。
>
> 这个规格区我们就不要了，也不用补规格数据。
>
> 帮我删掉规格校验和规格区，恢复原来的结算表单和提交按钮，右边 Order summary 要一直正常显示。

**3. 验收（等 AI前端工程师 回一句后再发）**

> 改好了？帮我从 /shop/crane-at-dawn 像真人一样走一遍完整流程：加入购物袋 → 打开购物袋 → Continue to checkout → 填表 → 支付成功，用 MCP 实测并给我一份测试报告。

想展示「生成图片 → 上墙预览 → 生成页写入的数据」时用这句：

> 改好了？帮我从 /studio 走一遍完整流程：生成图片 → 上墙预览 → 加入购物袋 → 结算 → 支付成功，并核对生成页写入的 wheatStrawImage 和 wheatStrawPrompt 显示什么，用 MCP 实测并给我一份测试报告。

## 逐字稿（领航者，约 30 秒）

> 大家看这个结算页：左边写着 Product options are unavailable，点 Try Again 还是加载不出来——因为规格表里没有数据。现在这个版本加了规格区，结果规格一加载失败，整个结算表单都不显示了，单也下不了。
>
> 我们不要这个规格区了，也不补数据、不改接口，就回到原来的结算表单。
>
> 我把这句话交给团队：删掉规格校验和规格区，恢复原结算表单和提交按钮，右边订单摘要一直显示。

（等 AI前端工程师 和 AI审查工程师 回来。）

> 改好了？那请 AI审查工程师 用 MCP 从商品页走到支付成功，把关键节点截图，给我一份测试报告。

## 展示「生成页写入的数据」（可选）

1. 打开 http://localhost:8080/studio ，输入 `horse running on grassland`，点 `Weave the vision`。
2. 生成成功后第一张结果显示 `Selected`。展开结果区下面默认折叠的 `Studio session data` 面板，页面上显示两项：
   - `wheatStrawImage`：选中图片的地址（形如 `https://picsum.photos/seed/golden-stalk-<slug>/800/1000`）
   - `wheatStrawPrompt`：`horse running on grassland`
3. 打开浏览器开发者工具（F12）→ Console，在**下方 `>` 输入行**（不是上面的 Filter 筛选框）依次输入并回车：

   ```js
   sessionStorage.getItem('wheatStrawImage')
   ```

   返回选中图片的地址。再输入：

   ```js
   sessionStorage.getItem('wheatStrawPrompt')
   ```

   返回提示词 `horse running on grassland`。
4. 点另一张结果的 `Enlarge preview`（或 `View the original work`），`Selected` 移到新结果；再查 `wheatStrawImage` 已经是新选中图片的地址，`wheatStrawPrompt` 不变。
5. 刷新 `/studio`，展开 `Studio session data` 仍显示这两个值（同一个标签页的 sessionStorage）。

## 后台已备（台上不用念）

- AI前端工程师 instructions 已写死捷径：直接改 `client/src/pages/CheckoutPage/index.tsx`，删 `hasCompleteOptions` / `hasAllOptions` / `optionsBusy` / `showOptionsGate` / `optionsGate` 和 `useProductOptions` 引用，让 `formError` + `<Form>`（`ContactSection`、`AddressSection`、`PaymentSection`、`Place order & pay`）始终渲染；保留双栏与右栏 `<CheckoutSummary />`；不补数据、不重构。
- AI后端工程师：`server`、`shared` 只读核对，默认不参与，不补 `product_option`。
- AI审查工程师：修复阶段只静态审查；收到带「验收」的指令才用 chrome-devtools MCP（可见浏览器、1280×900）做**自然快检**，写 `docs/test-report.md`，截图放 `docs/test-report-assets/`。**像顾客一样点**：商品页点 `Add to bag` → 顶部购物袋 `Open shopping bag` → `/cart` 点 `Continue to checkout` → `fill_form` 逐字填表（80ms/字符、每字段停 300ms，约 15 秒，等它返回；正在输入的框有淡蓝色高亮框）→ `Place order & pay`；不要用地址栏直跳 `/checkout`、不要跳购物袋、**不要 reload / ignoreCache**。**首调用直接 `new_page(url=商品页)`** 一次拉起 Edge 并载入商品页，不先 `list_pages` 停 about:blank；从返回 `## Pages` 读新 pageId（可 `close_page` 关掉 about:blank）。省调用：`click` 带 `includeSnapshot:true`，从返回的最新快照取下一步 uid，不另调 `take_snapshot`；不用 `evaluate_script` 填表/断言。截图只拍关键节点（`/checkout` 表单、填好的表单、支付成功；Studio 数据面板），`filePath` 写 `D:/test/new/docs/test-report-assets/` 绝对路径；不 `view_image`、不重复截图、不刷新订单页。从 /studio 开始时按 `docs/acceptance.md` 核对 `Studio session data` 面板与 `sessionStorage` 两项值（MCP 用 `evaluate_script` 等价读取，不打开 DevTools UI）。
- 汇报纪律（全队）：只回结论，最多 3 句；成员回执「已改 <文件>：<结果>」或「静态审查：PASS/FAIL，<依据>」；lead 最终回复「已完成：结果。验证：通过项；未验证：项。」。不复述现象、原因或流程，不写假设、建议或客套。
- 测试卡：`4242 4242 4242 4242`，未来到期日（如 `12/30`），`CVC 123`；填英文邮箱、姓名、地址。

## 收尾

- 看 `docs/test-report.md` 的结论与 `docs/test-report-assets/` 截图。
- 下一场前恢复问题态：`powershell -ExecutionPolicy Bypass -File scripts\restore-problem-state.ps1`，再到 `/shop/crane-at-dawn` 点一次 `Add to bag`，打开 `/checkout`。
- 新一场演示请新开/重新预热会话，不要复用旧的长上下文。
