---
id: RedirectType
title: Redirect 型別
---

`Redirect` 型別用於表示 TanStack Router 中的重新導向動作。

```tsx
export type Redirect = {
  statusCode?: number
  throw?: any
  headers?: HeadersInit
} & NavigateOptions
```

- [`NavigateOptions`](../NavigateOptionsType.md)

## Redirect 屬性

`Redirect` 物件接受/包含以下屬性：

### `statusCode` 屬性

- 型別：`number`
- 可選的
- 重新導向時要使用的 HTTP 狀態碼

### `throw` 屬性

- 型別：`any`
- 可選的
- 如果提供，將拋出重新導向物件而不是返回它。這在某些情況下很有用，當在函式中 `throwing` 可能導致它的回傳型別為 `never` 時。在這種情況下，你可以使用 `redirect({ throw: true })` 來拋出重新導向物件而不是返回它。

### `headers` 屬性

- 型別：`HeadersInit`
- 可選的
- 重新導向時要使用的 HTTP 標頭。

### 導航屬性

由於 `Redirect` 擴展了 `NavigateOptions`，它也支援導航屬性：

- **`to`**：用於內部應用程式路由（例如，`/dashboard`、`../profile`）
- **`href`**：用於外部 URL（例如，`https://example.com`、`https://authprovider.com`）

> **重要**：對於外部 URL，請始終使用 `href` 屬性而不是 `to`。`to` 屬性專為應用程式內部的導航而設計。
