---
id: RegisterType
title: Register 型別
---

此型別用於向路由器實例註冊路由樹。這樣做可以解鎖 TanStack Router 的完整型別安全性，包括從 `@tanstack/react-router` 套件的頂層匯出。

```tsx
export type Register = {
  // router: [在此處填入你的路由器型別]
}
```

要向路由器實例註冊路由樹，請使用宣告合併將路由器實例的型別新增到 Register 介面的 `router` 屬性下：

## 範例

```tsx
const router = createRouter({
  // ...
})

declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router
  }
}
```
