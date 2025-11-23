---
id: ActiveLinkOptionsType
title: ActiveLinkOptions 型別
---

`ActiveLinkOptions` 型別擴展了 [`LinkOptions`](../LinkOptionsType.md) 型別，包含可用於描述連結在啟用時應如何設定樣式的額外選項。

```tsx
type ActiveLinkOptions = LinkOptions & {
  activeProps?:
    | React.AnchorHTMLAttributes<HTMLAnchorElement>
    | (() => React.AnchorHTMLAttributes<HTMLAnchorElement>)
  inactiveProps?:
    | React.AnchorHTMLAttributes<HTMLAnchorElement>
    | (() => React.AnchorHTMLAttributes<HTMLAnchorElement>)
}
```

## ActiveLinkOptions 屬性

`ActiveLinkOptions` 物件接受/包含以下屬性：

### `activeProps`

- `React.AnchorHTMLAttributes<HTMLAnchorElement>`
- 可選的
- 當連結處於啟用狀態時，將應用於錨點元素的屬性

### `inactiveProps`

- 型別：`React.AnchorHTMLAttributes<HTMLAnchorElement>`
- 可選的
- 當連結處於非啟用狀態時，將應用於錨點元素的屬性
