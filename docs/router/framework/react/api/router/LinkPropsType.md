---
id: LinkPropsType
title: LinkProps 型別
---

`LinkProps` 型別擴展了 [`ActiveLinkOptions`](../ActiveLinkOptionsType.md) 和 `React.AnchorHTMLAttributes<HTMLAnchorElement>` 型別，並包含 `Link` 元件特有的其他屬性。

```tsx
type LinkProps = ActiveLinkOptions &
  Omit<React.AnchorHTMLAttributes<HTMLAnchorElement>, 'children'> & {
    children?:
      | React.ReactNode
      | ((state: { isActive: boolean }) => React.ReactNode)
  }
```

## LinkProps 屬性

- 所有來自 [`ActiveLinkOptions`](../ActiveLinkOptionsType.md) 的屬性
- 所有來自 `React.AnchorHTMLAttributes<HTMLAnchorElement>` 的屬性

#### `children`

- 型別：`React.ReactNode | ((state: { isActive: boolean }) => React.ReactNode)`
- 選填
- 將在錨點元素內部渲染的子元素。如果提供函式，它將使用包含 `isActive` 布林值的物件呼叫，該值可用於確定連結是否處於活動狀態。
