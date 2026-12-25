# 演示任务：恢复原结算表单

> 状态：**问题复现态**，供 Orca 团队演示使用。
> 本轮修复口径：**删除规格校验和规格区，恢复原结算表单与提交按钮；不补规格数据。**
> 入口：http://localhost:8080/checkout （浏览器购物车里需有商品；`http://127.0.0.1:8080` 也可用）

## 一、错误现象（当前复现态）

- `/checkout` 左侧规格区显示：

  Product options are unavailable
  No complete set of product options is currently available. Please try again later.
  Try Again

- 点击 `Try Again` 只会重新请求同一批空数据，仍然无法加载规格。
- 规格未加载成功时，左侧不渲染结算表单，因此不能提交订单。
- 页面右侧的 `Order summary` 应正常显示商品、数量、小计、运费和总价。

## 二、错误原因

- `product_option` 表中没有数据；接口 `GET /api/products/options` 返回：

  ```json
  {"size":[],"frame":[],"mounting":[]}
  ```

- `client/src/pages/CheckoutPage/index.tsx` 中的完整规格判断 `hasCompleteOptions` 要求 `size`、`frame`、`mounting` 三组都存在已启用的选项；判断失败后进入规格不可用状态。
- 重试只是再次请求同一个空表，没有补数据或改变判断条件，所以重试无效。

## 三、复现态是怎么来的（背景，不是本轮要做的改动）

原结算页左栏是结算表单，右栏是 `CheckoutSummary`。复现态在此基础上加入了规格读取与规格区：

- `CheckoutPage` 保留原页面的双栏布局，右侧始终渲染 `CheckoutSummary`；
- 只用规格区替换左栏内容：规格不可用时显示规格提示和 `Try Again`，不再提前返回一个把右侧栏删掉的全新布局；
- 规格提示只使用英文。

新增的规格读取链路：

| 层 | 位置 |
| --- | --- |
| 接口控制器 | `server/modules/catalog/catalog.controller.ts`（`@Get('options')` → `options()`） |
| 查询服务 | `server/modules/catalog/catalog.service.ts`（`options()`） |
| 数据表定义 | `server/database/schema.ts`（`productOption` / `product_option`） |
| 前端查询 Hook | `client/src/hooks/use-store.ts`（`useProductOptions`）→ `client/src/api/store/index.ts`（`getProductOptions` → `/api/products/options`） |
| 共享类型 | `shared/api.interface.ts`（`ProductOptionsByCategory`） |

## 四、本轮修复口径（AI前端工程师按这个直接做）

**总则：删除规格校验和规格区，恢复原结算表单与提交按钮。不补规格数据。**

只改 `client/src/pages/CheckoutPage/index.tsx`：

1. 删除规格校验：`hasCompleteOptions`、`hasAllOptions`、`optionsBusy`、`showOptionsGate`。
2. 删除 `optionsGate` 整个规格区，以及 `useProductOptions`、`ProductOptionsByCategory` 引用和不再使用的图标 import（`RefreshCw`、`SlidersHorizontal`）。
3. 左栏直接渲染原来的 `formError` 提示 + `<Form>`：`ContactSection`、`AddressSection`、`PaymentSection` 和 `Place order & pay` 提交按钮始终显示，不再由规格状态控制。
4. 保留原双栏布局 `<div className="mt-10 grid gap-10 lg:grid-cols-[minmax(0,1fr)_380px] lg:gap-12">`，右栏 `<CheckoutSummary />` 始终渲染。
5. 其余表单逻辑（`useForm`、`onSubmit`、下单、支付、清空购物车、跳转）和样式、文案保持不动。

不要做：不要往 `product_option` 补数据；不要改 `GET /api/products/options`、`useProductOptions`、schema 或 `shared`；不要改其他页面；不要重构。

修复后应保留的文案：`Secure Checkout`、`Checkout`、`Order summary`、`Place order & pay`。
