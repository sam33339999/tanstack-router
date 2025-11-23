---
id: ParsedLocationType
title: ParsedLocation 型別
---

`ParsedLocation` 型別表示 TanStack Router 中已解析的位置。它包含有關當前位置的大量有用資訊，包括路徑名稱、搜尋參數、雜湊、位置狀態和路由遮罩資訊。

```tsx
interface ParsedLocation {
  href: string
  pathname: string
  search: TFullSearchSchema
  searchStr: string
  state: ParsedHistoryState
  hash: string
  maskedLocation?: ParsedLocation
  unmaskOnReload?: boolean
}
```
