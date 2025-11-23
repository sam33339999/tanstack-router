---
id: NotFoundErrorType
title: NotFoundError
---

`NotFoundError` 型別用於表示 TanStack Router 中的找不到錯誤。

```tsx
export type NotFoundError = {
  global?: boolean
  data?: any
  throw?: boolean
  routeId?: string
  headers?: HeadersInit
}
```

## NotFoundError 屬性

`NotFoundError` 物件接受/包含以下屬性：

### `global` 屬性（⚠️ 已棄用，請改用 `routeId: rootRouteId`）

- 型別：`boolean`
- 可選的 - `預設值：false`
- 如果為 true，找不到錯誤將由根路由的 `notFoundComponent` 處理，而不是從拋出它的路由向上冒泡。這與匯入根路由並呼叫 `RootRoute.notFound()` 具有相同的行為。

### `data` 屬性

- 型別：`any`
- 可選的
- 當處理找不到錯誤時，傳遞給 `notFoundComponent` 的自訂資料

### `throw` 屬性

- 型別：`boolean`
- 可選的 - `預設值：false`
- 如果提供，將拋出找不到物件而不是返回它。這在某些情況下很有用，當在函式中 `throwing` 可能導致它的回傳型別為 `never` 時。在這種情況下，你可以使用 `notFound({ throw: true })` 來拋出找不到物件而不是返回它。

### `route` 屬性

- 型別：`string`
- 可選的
- 將嘗試處理找不到錯誤的路由 ID。如果路由沒有 `notFoundComponent`，錯誤將向上冒泡到父路由（如有必要，由根路由處理）。預設情況下，TanStack Router 將嘗試使用拋出錯誤的路由來處理找不到錯誤。

### `headers` 屬性

- 型別：`HeadersInit`
- 可選的
- 在伺服器端處理找不到錯誤時要包含的 HTTP 標頭。
