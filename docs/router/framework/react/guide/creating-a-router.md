---
title: 建立路由器
---

## `Router` 類別

當你準備開始使用路由器時，你需要建立一個新的 `Router` 實例。路由器實例是 TanStack Router 的核心，負責管理路由樹、匹配路由，以及協調導航和路由轉換。它也是配置路由器全域設定的地方。

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  // ...
})
```

## 路由樹

你可能很快就會注意到 `Router` 建構函式需要一個 `routeTree` 選項。這是路由器用來匹配路由和渲染元件的路由樹。

無論你使用的是[基於檔案的路由](../../routing/file-based-routing.md)還是[基於程式碼的路由](../../routing/code-based-routing.md)，你都需要將路由樹傳遞給 `createRouter` 函式:

### 檔案系統路由樹

如果你使用我們推薦的基於檔案的路由，那麼你生成的路由樹檔案很可能在預設的 `src/routeTree.gen.ts` 位置建立。如果你使用了自訂位置，則需要從該位置匯入路由樹。

```tsx
import { routeTree } from './routeTree.gen'
```

### 基於程式碼的路由樹

如果你使用基於程式碼的路由，那麼你可能是使用根路由的 `addChildren` 方法手動建立路由樹:

```tsx
const routeTree = rootRoute.addChildren([
  // ...
])
```

## 路由器型別安全

> [!IMPORTANT]
> 不要跳過這個部分！⚠️

TanStack Router 為 TypeScript 提供了出色的支援，甚至包括你意想不到的功能，例如直接從函式庫進行的裸匯入！為了實現這一點，你必須使用 TypeScript 的[宣告合併](https://www.typescriptlang.org/docs/handbook/declaration-merging.html)功能來註冊路由器的型別。這是透過在 `@tanstack/react-router` 上擴充 `Register` 介面，並加入一個具有 `router` 實例型別的 `router` 屬性來完成的:

```tsx
declare module '@tanstack/react-router' {
  interface Register {
    // 這會推斷我們路由器的型別，並在整個專案中註冊它
    router: typeof router
  }
}
```

註冊路由器後，你將在整個專案中獲得與路由相關的型別安全。

## 404 找不到頁面路由

如同先前指南中承諾的，我們現在將介紹 `notFoundRoute` 選項。此選項用於配置當找不到其他合適的匹配時將渲染的路由。這對於渲染 404 頁面或重定向到預設路由很有用。

如果你使用基於檔案或基於程式碼的路由，則需要在 `createRootRoute` 中加入 `notFoundComponent` 鍵:

```tsx
export const Route = createRootRoute({
  component: () => (
    // ...
  ),
  notFoundComponent: () => <div>404 找不到頁面</div>,
});
```

## 其他選項

還有許多其他選項可以傳遞給 `Router` 建構函式。你可以在 [API 參考](../../api/router/RouterOptionsType.md)中找到完整的列表。
