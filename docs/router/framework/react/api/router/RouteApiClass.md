---
id: RouteApiClass
title: RouteApi 類別
---

> [!CAUTION]
> 此類別已被棄用，將在 TanStack Router 的下一個主要版本中移除。
> 請改用 [`getRouteApi`](../getRouteApiFunction.md) 函式。

`RouteApi` 類別提供常用 Hook 的型別安全版本，如 `useParams`、`useSearch`、`useRouteContext`、`useNavigate`、`useLoaderData` 和 `useLoaderDeps`，這些 Hook 已預先綁定到特定的路由 ID 和相應的已註冊路由型別。

## 建構函式選項

`RouteApi` 建構函式接受單一參數：用於配置 `RouteApi` 實例的 `options`。

### `opts.routeId` 選項

- 型別：`string`
- 必要的
- `RouteApi` 實例將綁定到的路由 ID

## 建構函式回傳值

- 一個 [`RouteApi`](../RouteApiType.md) 實例，已預先綁定到呼叫時使用的路由 ID。

## 範例

```tsx
import { RouteApi } from '@tanstack/react-router'

const routeApi = new RouteApi({ id: '/posts' })

export function PostsPage() {
  const posts = routeApi.useLoaderData()
  // ...
}
```
