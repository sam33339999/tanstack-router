---
id: getRouteApiFunction
title: getRouteApi 函式
---

`getRouteApi` 函式提供常用 Hook 的型別安全版本，如 `useParams`、`useSearch`、`useRouteContext`、`useNavigate`、`useLoaderData` 和 `useLoaderDeps`，這些 Hook 已預先綁定到特定的路由 ID 和相應的已註冊路由型別。

## getRouteApi 選項

`getRouteApi` 函式接受單一參數，一個 `routeId` 字串字面量。

### `routeId` 選項

- 型別：`string`
- 必要的
- [`RouteApi`](../RouteApiClass.md) 實例將綁定到的路由 ID

## getRouteApi 回傳值

- 一個 [`RouteApi`](../RouteApiType.md) 實例，已預先綁定到呼叫 `getRouteApi` 函式時使用的路由 ID。

## 範例

```tsx
import { getRouteApi } from '@tanstack/react-router'

const routeApi = getRouteApi('/posts')

export function PostsPage() {
  const posts = routeApi.useLoaderData()
  // ...
}
```
