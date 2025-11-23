---
id: LinkOptionsType
title: LinkOptions 型別
---

`LinkOptions` 型別擴展了 [`NavigateOptions`](../NavigateOptionsType.md) 型別，包含 TanStack Router 在處理實際錨點元素屬性時可以使用的額外選項。

```tsx
type LinkOptions = NavigateOptions & {
  target?: HTMLAnchorElement['target']
  activeOptions?: ActiveOptions
  preload?: false | 'intent'
  preloadDelay?: number
  disabled?: boolean
}
```

## LinkOptions 屬性

`LinkOptions` 物件接受/包含以下屬性：

### `target`

- 型別：`HTMLAnchorElement['target']`
- 可選的
- 標準錨點標籤的 target 屬性

### `activeOptions`

- 型別：`ActiveOptions`
- 可選的
- 用於確定連結是否處於啟用狀態的選項

### `preload`

- 型別：`false | 'intent' | 'viewport' | 'render'`
- 可選的
- 如果設定，連結的預載入策略將被設定為此值。
- 更多資訊請參閱[預載入指南](../../../guide/preloading.md)。

### `preloadDelay`

- 型別：`number`
- 可選的
- 延遲意圖預載入指定的毫秒數。如果意圖在此延遲之前退出，預載入將被取消。

### `disabled`

- 型別：`boolean`
- 可選的
- 如果為 true，將渲染不帶 href 屬性的連結
