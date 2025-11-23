---
id: createRootRouteWithContextFunction
title: createRootRouteWithContext 函式
---

`createRootRouteWithContext` 函式是一個輔助函式，可用於建立需要在建立路由器時滿足上下文型別的根路由實例。

## createRootRouteWithContext 泛型

`createRootRouteWithContext` 函式接受單一泛型參數：

### `TRouterContext` 泛型

- 型別：`TRouterContext`
- 可選的，**但建議使用**。
- 建立路由器時需要滿足的上下文型別

## createRootRouteWithContext 回傳值

- 一個工廠函式，可用於建立新的 [`createRootRoute`](../createRootRouteFunction.md) 實例。
- 它接受單一參數，與 [`createRootRoute`](../createRootRouteFunction.md) 函式相同。

## 範例

```tsx
import {
  createRootRouteWithContext,
  createRouter,
} from '@tanstack/react-router'
import { QueryClient } from '@tanstack/react-query'

interface MyRouterContext {
  queryClient: QueryClient
}

const rootRoute = createRootRouteWithContext<MyRouterContext>()({
  component: () => <Outlet />,
  // ... 根路由選項
})

const routeTree = rootRoute.addChildren([
  // ... 其他路由
])

const queryClient = new QueryClient()

const router = createRouter({
  routeTree,
  context: {
    queryClient,
  },
})
```
