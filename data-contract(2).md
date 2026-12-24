# 数据约定卡 · 产品定制页（最终版）

---

## 1. 创作页 → 产品定制页

| 数据         | 谁写（文件 : 行）                       | 键（sessionStorage）        | 谁读（文件 : 行）                  | 说明             |
| ------------ | --------------------------------------- | --------------------------- | ---------------------------------- | ---------------- |
| 选中的图片   | 生成页 `WheatStrawGenerator.tsx` : 98 | `wheatStrawImage`         | 定制页 `customize/page.tsx` : 85 | 选中图片的地址   |
| 提示词       | 生成页 `WheatStrawGenerator.tsx` : 99 | `wheatStrawPrompt`        | 定制页 : 87                        | 用户输入的提示词 |
| 原图（可选） | 生成页                                  | `wheatStrawOriginalImage` | 定制页 : 86                        | 可选             |

```ts
// 生成页（写）——选图后点「选择产品规格」时执行
sessionStorage.setItem('wheatStrawImage', selectedImageUrl);
sessionStorage.setItem('wheatStrawPrompt', prompt);

// 定制页（读）
const storedImage = sessionStorage.getItem('wheatStrawImage');
const storedPrompt = sessionStorage.getItem('wheatStrawPrompt');
```

- 读不到 `wheatStrawImage`（没有图片直接访问）→ 回 `/wheat-straw`，不白屏。
- 键名两处**必须完全一致**（多一个 s 就会白屏）。

## 2. 产品定制页 → 结算页

提交时写入 **`sessionStorage.wheatStrawOrderData`**（JSON），然后 `router.push('/wheat-straw/checkout')`。

```js
{
  // 收货信息
  recipientName, recipientPhone, shippingAddress, shippingCity,
  shippingProvince, shippingCountry,
  shippingPostalCode, customerNote,
  // 上一页带来的
  imageUrl, originalImageUrl, prompt,
  // 价格
  basePrice: 9900,
  totalPrice: 9900,
  // 规格
  sizeOptionId: null,
  frameOptionId: null,
  mountingOptionId: null
}
```

结算页读这些字段：`imageUrl`、`prompt`、`basePrice`、`totalPrice`、`recipient* / shipping*`。

## 3. 价格约定

| 项     | 值                                             |
| ------ | ---------------------------------------------- |
| 基础价 | `BASE_PRICE = 9900`（**分**，即 $680） |
| 加价   | 尺寸 / 画框 / 装裱， priceAdjustment`）        |
| 显示   | 价格明细：Base Price → Total                  |
