---
id: ParsedHistoryStateType
title: ParsedHistoryState 型別
---

`ParsedHistoryState` 型別表示已解析的狀態物件。除了 `HistoryState` 之外，它還包含路由的索引和唯一鍵。

```tsx
export type ParsedHistoryState = HistoryState & {
  key?: string // TODO: 在 v2 中移除 - 改用 __TSR_key
  __TSR_key?: string
  __TSR_index: number
}
```
