---
id: createLazyRouteFunction
title: createLazyRoute 函式
---

`createLazyRoute` 函式用於建立部分基於程式碼的路由實例，當匹配時會延遲載入。此路由實例只能用於配置路由的[非關鍵屬性](../../../guide/code-splitting.md#how-does-tanstack-router-split-code)，例如 `component`、`pendingComponent`、`errorComponent` 和 `notFoundComponent`。

## createLazyRoute 選項

`createLazyRoute` 函式接受單一參數，型別為 `string`，表示路由的 `id`。

### `id`

- 型別：`string`
- 必要的
- 路由的路由 ID。

### createLazyRoute 回傳值

一個新函式，接受單一參數，為 [`RouteOptions`](../RouteOptionsType.md) 型別的部分，將用於配置檔案 [`Route`](../RouteType.md) 實例。

- 型別：

```tsx
Pick<
  RouteOptions,
  'component' | 'pendingComponent' | 'errorComponent' | 'notFoundComponent'
>
```

- [`RouteOptions`](../RouteOptionsType.md)

> ⚠️ 注意：此路由實例必須使用 `createRoute` 函式返回的 `lazy` 方法手動延遲載入到其關鍵路由實例上。

### 範例

```tsx
// src/route-pages/index.tsx
import { createLazyRoute } from '@tanstack/react-router'

export const Route = createLazyRoute('/')({
  component: IndexComponent,
})

function IndexComponent() {
  const data = Route.useLoaderData()
  return <div>{data}</div>
}

// src/routeTree.tsx
import {
  createRootRouteWithContext,
  createRoute,
  Outlet,
} from '@tanstack/react-router'

interface MyRouterContext {
  foo: string
}

const rootRoute = createRootRouteWithContext<MyRouterContext>()({
  component: () => <Outlet />,
})

const indexRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: '/',
}).lazy(() => import('./route-pages/index').then((d) => d.Route))

export const routeTree = rootRoute.addChildren([indexRoute])
```
