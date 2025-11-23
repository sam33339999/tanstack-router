---
id: createRootRouteFunction
title: createRootRoute 函式
---

`createRootRoute` 函式返回一個新的根路由實例。根路由實例隨後可用於建立路由樹。

## createRootRoute 選項

用於配置根路由實例的選項。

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

- [`RouteOptions`](../RouteOptionsType.md)
- 可選的

## createRootRoute 回傳值

一個新的 [`Route`](../RouteType.md) 實例。

## 範例

```tsx
import { createRootRoute, createRouter, Outlet } from '@tanstack/react-router'

const rootRoute = createRootRoute({
  component: () => <Outlet />,
  // ... 根路由選項
})

const routeTree = rootRoute.addChildren([
  // ... 其他路由
])

const router = createRouter({
  routeTree,
})
```
