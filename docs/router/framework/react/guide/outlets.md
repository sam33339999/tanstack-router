---
title: Outlets
---

巢狀路由意味著路由可以嵌套在其他路由中，包括它們的渲染方式。那麼我們該如何告訴路由在哪裡渲染這些巢狀內容呢？

## `Outlet` 組件

`Outlet` 組件用於渲染下一個可能匹配的子路由。`<Outlet />` 不接受任何 props，並且可以在路由的組件樹中的任何位置渲染。如果沒有匹配的子路由，`<Outlet />` 將渲染 `null`。

> [!TIP]
> 如果路由的 `component` 未定義，它將自動渲染一個 `<Outlet />`。

一個很好的例子是配置應用程式的根路由。讓我們為根路由添加一個組件，它會渲染一個標題，然後用 `<Outlet />` 來渲染頂層路由。

```tsx
import { createRootRoute, Outlet } from '@tanstack/react-router'

export const Route = createRootRoute({
  component: RootComponent,
})

function RootComponent() {
  return (
    <div>
      <h1>My App</h1>
      <Outlet /> {/* 這是子路由渲染的位置 */}
    </div>
  )
}
```
