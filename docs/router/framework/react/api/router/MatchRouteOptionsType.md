---
id: MatchRouteOptionsType
title: MatchRouteOptions 型別
---

`MatchRouteOptions` 型別用於描述在匹配路由時可以使用的選項。

```tsx
interface MatchRouteOptions {
  pending?: boolean
  caseSensitive?: boolean /* @deprecated */
  includeSearch?: boolean
  fuzzy?: boolean
}
```

## MatchRouteOptions 屬性

`MatchRouteOptions` 型別具有以下屬性：

### `pending` 屬性

- 型別：`boolean`
- 可選的
- 如果為 `true`，將匹配待處理的位置而不是當前位置

### ~~`caseSensitive`~~ 屬性（已棄用）

- 型別：`boolean`
- 可選的
- 如果為 `true`，將以區分大小寫的方式匹配當前位置
- 請改為在路由定義中聲明大小寫敏感性，或使用路由器上的 `caseSensitive` 選項為所有路由全域設定

### `includeSearch` 屬性

- 型別：`boolean`
- 可選的
- 如果為 `true`，將使用深度包含檢查匹配當前位置的搜尋參數。例如，`{ a: 1 }` 將匹配當前位置為 `{ a: 1, b: 2 }` 的情況

### `fuzzy` 屬性

- 型別：`boolean`
- 可選的
- 如果為 `true`，將使用模糊匹配來匹配當前位置。例如，`/posts` 將匹配當前位置為 `/posts/123` 的情況
