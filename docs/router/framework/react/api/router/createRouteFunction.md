---
id: createRouteFunction
title: createRoute 函式
---

`createRoute` 函式實作返回一個 [`Route`](../RouteType.md) 實例。路由實例隨後可以傳遞給根路由的子路由以建立路由樹，然後傳遞給路由器。

## createRoute 選項

- 型別：[`RouteOptions`](../RouteOptionsType.md)
- 必要的
- 用於配置路由實例的選項

## createRoute 回傳值

一個新的 [`Route`](../RouteType.md) 實例。

## 範例

```tsx
import { createRoute } from '@tanstack/react-router'
import { rootRoute } from './__root'

const Route = createRoute({
  getParentRoute: () => rootRoute,
  path: '/',
  loader: () => {
    return 'Hello World'
  },
  component: IndexComponent,
})

function IndexComponent() {
  const data = Route.useLoaderData()
  return <div>{data}</div>
}
```
