---
title: 常見問題
---

歡迎來到 TanStack Router 常見問題！在這裡你會找到關於 TanStack Router 常見問題的答案。如果你有這裡沒有回答的問題，請隨時在 [TanStack Discord](https://tlinz.com/discord) 中提問。

## 為什麼你應該選擇 TanStack Router 而不是其他路由器？

要回答這個問題，重要的是要看看這個領域中的其他選項。有許多替代方案可供選擇，但只有少數被廣泛採用並積極維護：

- **Next.js** - 被廣泛認為是啟動新 React 專案的領先框架。其設計專注於效能、開發工作流程和尖端技術。該框架的 API 和抽象層雖然強大，但有時可能會顯得不標準。快速成長和業界採用帶來了功能豐富的體驗，有時會導致更陡峭的學習曲線和增加的開銷。
- **Remix / React Router** - 基於歷史上成功的 React Router，Remix 提供了強大的開發者和使用者體驗。其 API 和架構願景牢牢紮根於 Request/Response 等 Web 標準，強調跨各種 JavaScript 環境的適應性。它的許多 API 和抽象層設計良好，並影響了 TanStack Router 的不少 API。然而，其僵化的設計、將型別安全作為附加功能整合，以及有時嚴格遵守平台 API 可能會對某些開發者造成限制。

這些框架和路由器各有優勢，但它們也帶來了可能不符合每個專案需求的取捨。TanStack Router 旨在透過提供旨在改善開發者體驗的路由 API 來取得平衡，而不犧牲靈活性或效能。

## TanStack Router 是一個框架嗎？

TanStack Router 本身並不是傳統意義上的「框架」，因為它沒有解決一些其他常見的全端問題。然而，TanStack Router 被設計為可升級為全端框架，當與其他處理打包、部署和伺服器端特定功能的工具結合使用時。這就是為什麼我們目前正在開發 [TanStack Start](https://tanstack.com/start)，這是一個建立在 TanStack Router 和 Vite 之上的全端框架。
要深入了解 TanStack Router 的歷史，請隨時閱讀 [TanStack Router 的歷史](../decisions-on-dx.md#tanstack-routers-origin-story)。

## 我應該將 `routeTree.gen.ts` 檔案提交到 git 嗎？

是的！雖然路由樹檔案（即 `routeTree.gen.ts`）是由 TanStack Router 生成的，但它本質上是應用程式執行時的一部分，而不是建構產物。路由樹檔案是應用程式原始碼的關鍵部分，TanStack Router 使用它在執行時建構應用程式的路由。

你應該將此檔案提交到 git，以便其他開發者可以使用它來建構你的應用程式。

## 我可以條件式地渲染根路由元件嗎？

不行，根路由始終會被渲染，因為它是應用程式的入口點。

如果你需要條件式地渲染路由的元件，這通常意味著頁面內容需要根據某些條件（例如使用者身份驗證）而有所不同。對於這種使用案例，你應該使用[版面路由](../routing/routing-concepts.md#layout-routes)或[無路徑版面路由](../routing/routing-concepts.md#pathless-layout-routes)來條件式地渲染內容。

你可以使用路由的 `beforeLoad` 函式中的條件檢查來限制對這些路由的存取。

<details>
<summary>這看起來像什麼？</summary>

```tsx
// src/routes/_pathless-layout.tsx
import { createFileRoute, Outlet } from '@tanstack/react-router'
import { isAuthenticated } from '../utils/auth'

export const Route = createFileRoute('/_pathless-layout', {
  beforeLoad: async () => {
    // 檢查使用者是否已驗證
    const authed = await isAuthenticated()
    if (!authed) {
      // 將使用者重新導向到登入頁面
      return '/login'
    }
  },
  component: PathlessLayoutRouteComponent,
  // ...
})

function PathlessLayoutRouteComponent() {
  return (
    <div>
      <h1>你已通過驗證</h1>
      <Outlet />
    </div>
  )
}
```

</details>
