---
id: create-route-property-order
title: 確保 createRoute 函式的型別推斷敏感屬性順序正確
---

對於以下函式，由於型別推斷的關係，傳入物件的屬性順序很重要：

- `createRoute`
- `createFileRoute`
- `createRootRoute`
- `createRootRouteWithContext`

正確的屬性順序如下

- `params`、`validateSearch`
- `loaderDeps`、`search.middlewares`、`ssr`
- `context`
- `beforeLoad`
- `loader`
- `onEnter`、`onStay`、`onLeave`、`head`、`scripts`、`headers`、`remountDeps`

所有其他屬性對順序不敏感，因為它們不依賴型別推斷。

## 規則詳情

此規則的**錯誤**程式碼範例：

```tsx
/* eslint "@tanstack/router/create-route-property-order": "warn" */
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/path')({
  loader: async ({context}) => {
    await context.queryClient.ensureQueryData(getQueryOptions(context.hello)),
  },
  beforeLoad: () => ({hello: 'world'})
})
```

此規則的**正確**程式碼範例：

```tsx
/* eslint "@tanstack/router/create-route-property-order": "warn" */
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/path')({
  beforeLoad: () => ({hello: 'world'}),
  loader: async ({context}) => {
    await context.queryClient.ensureQueryData(getQueryOptions(context.hello)),
  }
})
```

## 屬性

- [x] ✅ 推薦使用
- [x] 🔧 可自動修復
