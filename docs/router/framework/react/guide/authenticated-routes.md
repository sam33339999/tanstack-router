---
id: authenticated-routes
title: 認證路由
---

認證是網頁應用程式中極為常見的需求。在本指南中，我們將介紹如何使用 TanStack Router 來建立受保護的路由，以及當使用者嘗試存取這些路由時，如何將他們重新導向到登入頁面。

## `route.beforeLoad` 選項

`route.beforeLoad` 選項允許你指定一個在路由載入之前會被呼叫的函式。它會接收與 `route.loader` 函式相同的所有參數。這是檢查使用者是否已驗證的絕佳位置,如果使用者未驗證,可以將他們重新導向到登入頁面。

`beforeLoad` 函式會按照以下順序相對於其他路由載入函式執行:

- 路由匹配 (由上而下)
  - `route.params.parse`
  - `route.validateSearch`
- 路由載入 (包含預載入)
  - **`route.beforeLoad`**
  - `route.onError`
- 路由載入 (平行)
  - `route.component.preload?`
  - `route.load`

**重要的是要知道,路由的 `beforeLoad` 函式會在其任何子路由的 `beforeLoad` 函式之前被呼叫。** 它本質上是該路由及其所有子路由的中介軟體函式。

**如果你在 `beforeLoad` 中拋出錯誤,它的所有子路由都不會嘗試載入**。

## 重新導向

雖然不是必需的,但某些認證流程需要重新導向到登入頁面。要做到這一點,你可以在 `beforeLoad` 中 **拋出 `redirect()`**:

```tsx
// src/routes/_authenticated.tsx
export const Route = createFileRoute('/_authenticated')({
  beforeLoad: async ({ location }) => {
    if (!isAuthenticated()) {
      throw redirect({
        to: '/login',
        search: {
          // 使用當前位置來在登入後進行重新導向
          // (不要使用 `router.state.resolvedLocation`,因為它可能
          // 會落後於實際的當前位置)
          redirect: location.href,
        },
      })
    }
  },
})
```

> [!TIP]
> `redirect()` 函式接受與 `navigate` 函式相同的所有選項,因此如果你想要取代當前的歷史記錄項目而不是新增一個新項目,可以傳遞像 `replace: true` 這樣的選項。

當使用者驗證完成後,通常的做法是將他們重新導向回他們原本嘗試存取的頁面。要做到這一點,你可以利用我們在原始重新導向中新增的 `redirect` 搜尋參數。由於我們將用原來的 URL 取代整個 URL,因此 `router.history.push` 比 `router.navigate` 更適合用於此目的:

```tsx
router.history.push(search.redirect)
```

## 不進行重新導向的認證

某些應用程式選擇不將使用者重新導向到登入頁面,而是讓使用者停留在同一個頁面上,並顯示一個登入表單,該表單要麼取代主要內容,要麼透過模態框隱藏它。這在 TanStack Router 中也是可行的,只需簡單地短路渲染通常會渲染子路由的 `<Outlet />` 即可:

```tsx
// src/routes/_authenticated.tsx
export const Route = createFileRoute('/_authenticated')({
  component: () => {
    if (!isAuthenticated()) {
      return <Login />
    }

    return <Outlet />
  },
})
```

這會讓使用者停留在同一個頁面上,但仍然允許你渲染登入表單。一旦使用者驗證完成,你可以簡單地渲染 `<Outlet />`,子路由就會被渲染。

## 使用 React Context/Hook 進行認證

如果你的認證流程依賴於與 React Context 和/或 Hook 的互動,你需要使用 `router.context` 選項將認證狀態傳遞給 TanStack Router。

> [!IMPORTANT]
> React Hook 不應該在 React 元件之外使用。如果你需要在 React 元件之外使用 Hook,你需要在包裹 `<RouterProvider />` 的元件中從 Hook 提取返回的狀態,然後將返回的值傳遞給 TanStack Router。

我們將在 [Router Context](../router-context.md) 章節中詳細介紹 `router.context` 選項。

這裡有一個在 TanStack Router 中使用 React Context 和 Hook 來保護已驗證路由的範例。請參閱 [Authenticated Routes 範例](https://github.com/TanStack/router/tree/main/examples/react/authenticated-routes) 中的完整工作設定。

- `src/routes/__root.tsx`

```tsx
import { createRootRouteWithContext } from '@tanstack/react-router'

interface MyRouterContext {
  // 你的 useAuth Hook 的 ReturnType 或你的 AuthContext 的值
  auth: AuthState
}

export const Route = createRootRouteWithContext<MyRouterContext>()({
  component: () => <Outlet />,
})
```

- `src/router.tsx`

```tsx
import { createRouter } from '@tanstack/react-router'

import { routeTree } from './routeTree.gen'

export const router = createRouter({
  routeTree,
  context: {
    // auth 初始會是 undefined
    // 我們將從 React 元件內部傳遞認證狀態
    auth: undefined!,
  },
})
```

- `src/App.tsx`

```tsx
import { RouterProvider } from '@tanstack/react-router'

import { AuthProvider, useAuth } from './auth'

import { router } from './router'

function InnerApp() {
  const auth = useAuth()
  return <RouterProvider router={router} context={{ auth }} />
}

function App() {
  return (
    <AuthProvider>
      <InnerApp />
    </AuthProvider>
  )
}
```

然後在已驗證的路由中,你可以使用 `beforeLoad` 函式檢查認證狀態,如果使用者未登入,則 **拋出 `redirect()`** 到你的 **登入路由**。

- `src/routes/dashboard.route.tsx`

```tsx
import { createFileRoute, redirect } from '@tanstack/react-router'

export const Route = createFileRoute('/dashboard')({
  beforeLoad: ({ context, location }) => {
    if (!context.auth.isAuthenticated) {
      throw redirect({
        to: '/login',
        search: {
          redirect: location.href,
        },
      })
    }
  },
})
```

你也可以 _選擇性地_ 使用 [不進行重新導向的認證](#不進行重新導向的認證) 方法來顯示登入表單,而不是呼叫 **redirect**。

這種方法也可以與無路徑路由或佈局路由結合使用,以保護其父路由下的所有路由。

## 相關操作指南

關於詳細的逐步實作指南,請參閱:

- [如何設定基本認證](../../how-to/setup-authentication.md) - 使用 React Context 和受保護路由的完整設定
- [如何整合認證提供者](../../how-to/setup-auth-providers.md) - 使用 Auth0、Clerk 或 Supabase
- [如何設定基於角色的存取控制](../../how-to/setup-rbac.md) - 實作權限和基於角色的路由

## 範例

儲存庫中提供了可運作的認證範例:

- [基本認證範例](https://github.com/TanStack/router/tree/main/examples/react/authenticated-routes) - 使用 Context 的簡單認證
- [Firebase 認證](https://github.com/TanStack/router/tree/main/examples/react/authenticated-routes-firebase) - Firebase Auth 整合
- [TanStack Start 認證範例](https://github.com/TanStack/router/tree/main/examples/react) - 使用 TanStack Start 的各種認證實作
