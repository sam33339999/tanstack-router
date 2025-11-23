---
id: NotFoundRouteClass
title: NotFoundRoute 類別
---

> [!CAUTION]
> 此類別已被棄用，將在 TanStack Router 的下一個主要版本中移除。
> 請使用路由配置期間提供的 `notFoundComponent` 路由選項。
> 更多資訊請參閱[找不到錯誤指南](../../../guide/not-found-errors.md)。

`NotFoundRoute` 類別擴展了 `Route` 類別，可用於建立找不到路由實例。找不到路由實例可以傳遞給 `routerOptions.notFoundRoute` 選項，以為路由樹的每個分支配置預設的找不到/404 路由。

## 建構函式選項

`NotFoundRoute` 建構函式接受一個物件作為其唯一參數。

- 型別：

```tsx
Omit<
  RouteOptions,
  | 'path'
  | 'id'
  | 'getParentRoute'
  | 'caseSensitive'
  | 'parseParams'
  | 'stringifyParams'
>
```

- [RouteOptions](../RouteOptionsType.md)
- 必要的
- 用於配置找不到路由實例的選項。

## 範例

```tsx
import { NotFoundRoute, createRouter } from '@tanstack/react-router'
import { Route as rootRoute } from './routes/__root'
import { routeTree } from './routeTree.gen'

const notFoundRoute = new NotFoundRoute({
  getParentRoute: () => rootRoute,
  component: () => <div>Not found!!!</div>,
})

const router = createRouter({
  routeTree,
  notFoundRoute,
})

// ... 其他程式碼
```
