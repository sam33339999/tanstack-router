---
id: RouteClass
title: Route 類別
---

> [!CAUTION]
> 此類別已被廢棄，並將在 TanStack Router 的下一個主要版本中移除。
> 請改用 [`createRoute`](../createRouteFunction.md) 函式。

`Route` 類別實作了 `RouteApi` 類別，可用於建立路由實例。然後可以使用路由實例來建立路由樹。

## `Route` 建構函式

`Route` 建構函式接受一個物件作為其唯一參數。

### 建構函式選項

- 型別：[`RouteOptions`](../RouteOptionsType.md)
- 必填
- 將用於配置路由實例的選項

### 建構函式回傳值

一個新的 [`Route`](../RouteType.md) 實例。

## 範例

```tsx
import { Route } from '@tanstack/react-router'
import { rootRoute } from './__root'

const indexRoute = new Route({
  getParentRoute: () => rootRoute,
  path: '/',
  loader: () => {
    return 'Hello World'
  },
  component: IndexComponent,
})

function IndexComponent() {
  const data = indexRoute.useLoaderData()
  return <div>{data}</div>
}
```
