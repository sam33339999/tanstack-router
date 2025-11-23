---
title: 開發者體驗的決策
---

當人們第一次開始使用 TanStack Router 時，他們經常會有很多圍繞以下主題的問題：

> 為什麼我必須這樣做？

> 為什麼要這樣做？而不是那樣做？

> 我習慣這樣做，為什麼我應該改變？

這些都是有效的問題。在大多數情況下，人們習慣使用彼此非常相似的路由函式庫。它們都有類似的 API、類似的概念和類似的做事方式。

但 TanStack Router 是不同的。它不是你平常的路由函式庫。它不是你平常的狀態管理函式庫。它不是你平常的任何東西。

## TanStack Router 的起源故事

重要的是要記住，TanStack Router 的起源源於 [Nozzle.io](https://nozzle.io) 對客戶端路由解決方案的需求，該解決方案提供了一流的 _URL 搜尋參數_ 體驗，同時不影響其複雜儀表板所需的**_型別安全性_**。

因此，從 TanStack Router 的最初構想開始，其設計的每個方面都經過精心思考，以確保其型別安全性和開發者體驗是首屈一指的。

## TanStack Router 如何做到這一點？

> TypeScript！TypeScript！TypeScript！

TanStack Router 的每個方面都被設計為盡可能型別安全，這是透過充分利用 TypeScript 的型別系統來實現的。這涉及使用一些非常先進和複雜的型別、型別推斷和其他功能，以確保開發者體驗盡可能流暢。

但為了實現這一點，我們必須做出一些偏離路由世界規範的決策。

1. [**路由配置樣板？**](#why-is-the-routers-configuration-done-this-way)：你必須以允許 TypeScript 盡可能推斷路由型別的方式定義路由。
2. [**路由器的 TypeScript 模組宣告？**](#declaring-the-router-instance-for-type-inference)：你必須使用 TypeScript 的模組宣告將 `Router` 實例傳遞給應用程式的其餘部分。
3. [**為什麼推薦基於檔案的路由而不是基於程式碼的路由？**](#why-is-file-based-routing-the-preferred-way-to-define-routes)：我們推薦基於檔案的路由作為定義路由的首選方式。

> 簡而言之；在使用 TanStack Router 的開發者體驗中做出的所有設計決策，都是為了讓你能夠獲得一流的型別安全體驗，同時不影響路由配置的控制、靈活性和可維護性。

## 為什麼路由器的配置要這樣做？

當你想要充分利用 TypeScript 的推斷功能時，你會很快意識到_泛型_是你最好的朋友。因此，TanStack Router 在各處都使用泛型，以確保盡可能推斷路由的型別。

這意味著你必須以允許 TypeScript 盡可能推斷路由型別的方式定義路由。

> 我可以使用 JSX 來定義路由嗎？

使用 JSX 來定義路由**完全不可行**，因為 TypeScript 將無法推斷路由器的路由配置型別。

```tsx
// ⛔️ 這是不可能的
function App() {
  return (
    <Router>
      <Route path="/posts" component={PostsPage} />
      <Route path="/posts/$postId" component={PostIdPage} />
      {/* ... */}
    </Router>
    // ^? TypeScript 無法推斷此配置中的路由
  )
}
```

而且由於這意味著你必須手動輸入 `<Link>` 元件的 `to` prop，並且在執行時才能捕捉到任何錯誤，所以這不是一個可行的選項。

> 也許我可以將路由定義為巢狀物件的樹？

```tsx
// ⛔️ 這個檔案會不斷增長...
const router = createRouter({
  routes: {
    posts: {
      component: PostsPage, // /posts
      children: {
        $postId: {
          component: PostIdPage, // /posts/$postId
        },
      },
    },
    // ...
  },
})
```

乍一看，這似乎是個好主意。很容易一次性視覺化整個路由階層。但這種方法有幾個很大的缺點，使其不適合大型應用程式：

- **它的可擴充性不是很好**：隨著應用程式的成長，樹會變得越來越大，越來越難以管理。而且由於它都定義在一個檔案中，維護起來會變得非常困難。
- **它不太適合程式碼分割**：你必須手動對每個元件進行程式碼分割，然後將其傳遞到路由的 `component` 屬性中，這會進一步使路由配置變得複雜，因為路由配置檔案會不斷增長。

當你開始使用路由器的更多功能時，例如巢狀上下文、載入器、搜尋參數驗證等，情況只會變得更糟。

> 那麼，定義路由的最佳方式是什麼？

我們發現定義路由的最佳方式是將路由配置的定義抽象到路由樹之外。然後將路由配置拼接成一個單一的、連貫的路由樹，然後將其傳遞給 `createRouter` 函式。

你可以閱讀更多關於[基於程式碼的路由](../routing/code-based-routing.md)的資訊，了解如何以這種方式定義路由。

> [!TIP]
> 覺得基於程式碼的路由有點太麻煩了？看看為什麼[基於檔案的路由](#why-is-file-based-routing-the-preferred-way-to-define-routes)是定義路由的首選方式。

## 為型別推斷宣告路由器實例

> 為什麼我必須宣告 `Router`？

> 這個宣告的東西對我來說太複雜了...

一旦你將路由建構成樹並將其傳遞給路由器實例（使用 `createRouter`），並且所有泛型都正確運作後，你需要以某種方式將此資訊傳遞給應用程式的其餘部分。

我們為此考慮了兩種方法：

1. **匯入**：你可以從建立路由器實例的檔案中匯入 `Router` 實例，並直接在元件中使用它。

```tsx
import { router } from '@/src/app'
export const PostsIdLink = () => {
  return (
    <Link<typeof router> to="/posts/$postId" params={{ postId: '123' }}>
      前往文章 123
    </Link>
  )
}
```

這種方法的缺點是，你必須在想要使用它的每個檔案中匯入整個 `Router` 實例。這可能導致套件大小增加，並且管理起來很麻煩，隨著應用程式的成長和使用路由器的更多功能，情況只會變得更糟。

2. **模組宣告**：你可以使用 TypeScript 的模組宣告將 `Router` 實例宣告為一個模組，該模組可用於應用程式中任何地方的型別推斷，而無需匯入它。

你將在應用程式中執行此操作一次。

```tsx
// src/app.tsx
declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router
  }
}
```

然後你可以在應用程式中的任何地方受益於其自動完成功能，而無需匯入它。

```tsx
export const PostsIdLink = () => {
  return (
    <Link
      to="/posts/$postId"
      // ^? TypeScript 會為你自動完成此項
      params={{ postId: '123' }} // 這個也是！
    >
      前往文章 123
    </Link>
  )
}
```

我們選擇了**模組宣告**，因為我們發現這是最具可擴充性和可維護性的方法，並且具有最少的開銷和樣板。

## 為什麼基於檔案的路由是定義路由的首選方式？

> 為什麼文件推薦基於檔案的路由？

> 我習慣在單一檔案中定義路由，為什麼我應該改變？

你會（很快）在 TanStack Router 文件中注意到的一件事是，我們推薦**基於檔案的路由**作為定義路由的首選方法。這是因為我們發現基於檔案的路由是定義路由最具可擴充性和可維護性的方式。

> [!TIP]
> 在繼續之前，重要的是你要對[基於程式碼的路由](../routing/code-based-routing.md)和[基於檔案的路由](../routing/file-based-routing.md)有良好的理解。

如前所述，TanStack Router 是為需要高度型別安全性和可維護性的複雜應用程式而設計的。為了實現這一點，路由器的配置已經以精確的方式完成，允許 TypeScript 盡可能推斷路由的型別。

使用 TanStack Router 設定_基本_應用程式的一個關鍵區別是，你的路由配置需要為 `getParentRoute` 提供一個函式，該函式返回當前路由的父路由。

```tsx
import { createRoute } from '@tanstack/react-router'
import { postsRoute } from './postsRoute'

export const postsIndexRoute = createRoute({
  getParentRoute: () => postsRoute,
  path: '/',
})
```

在這個階段，這樣做是為了讓 `postsIndexRoute` 的定義能夠知道它在路由樹中的位置，以便它能夠正確推斷父路由返回的 `context`、`path params`、`search params` 的型別。錯誤定義 `getParentRoute` 函式意味著父路由的屬性將無法被子路由正確推斷。

因此，這是路由配置的關鍵部分，如果做得不正確，就會成為失敗點。

但這只是設定基本應用程式的一部分。TanStack Router 要求將所有路由（包括根路由）拼接成一個**_路由樹_**，以便在模組上宣告 `Router` 實例以進行型別推斷之前，將其傳遞給 `createRouter` 函式。這是路由配置的另一個關鍵部分，如果做得不正確，就會成為失敗點。

> 🤯 如果這個路由樹在一個擁有約 40-50 個路由的應用程式中有自己的檔案，它可以輕鬆增長到 700 多行。

```tsx
const routeTree = rootRoute.addChildren([
  postsRoute.addChildren([postsIndexRoute, postsIdRoute]),
])
```

當你開始使用路由器的更多功能時，例如巢狀上下文、載入器、搜尋參數驗證等，這種複雜性只會增加。因此，在單一檔案中定義路由變得不再可行。因此，使用者最終會建立自己_半一致_的方式來跨多個檔案定義路由。這可能導致路由配置中的不一致和錯誤。

最後，還有程式碼分割的問題。隨著應用程式的成長，你會希望對元件進行程式碼分割，以減少應用程式的初始套件大小。當你在單一檔案中定義路由，甚至跨多個檔案時，這可能會有點令人頭疼。

```tsx
import { createRoute, lazyRouteComponent } from '@tanstack/react-router'
import { postsRoute } from './postsRoute'

export const postsIndexRoute = createRoute({
  getParentRoute: () => postsRoute,
  path: '/',
  component: lazyRouteComponent(() => import('../page-components/posts/index')),
})
```

所有這些樣板，無論對於提供一流的型別推斷體驗多麼重要，都可能有點令人不知所措，並可能導致路由配置中的不一致和錯誤。

...而且這個範例配置只是用於渲染單個程式碼分割的路由。想像一下，你必須為 40-50 個路由執行此操作。現在記住，你還沒有觸及路由器的 `context`、`loaders`、`search param validation` 和其他功能 🤕。

> 那麼，為什麼基於檔案的路由是首選方式？

TanStack Router 的基於檔案的路由旨在解決所有這些問題。它允許你以可預測的方式定義路由，易於管理和維護，並且隨著應用程式的成長而可擴充。

基於檔案的路由方法由 TanStack Router Bundler 外掛提供支援。它執行 3 個基本任務，解決使用基於程式碼的路由時路由配置中的痛點：

1. **路由配置樣板**：它為你的路由配置生成樣板。
2. **路由樹拼接**：它將你的路由配置拼接成一個單一的、連貫的路由樹。此外，在背景中，它會正確更新路由配置，以定義 `getParentRoute` 函式，將路由與其父路由配對。
3. **程式碼分割**：它會自動對路由內容元件進行程式碼分割，並使用正確的元件更新路由配置。此外，在執行時，它確保在訪問路由時載入正確的元件。

讓我們看看前面範例的路由配置在使用基於檔案的路由時會是什麼樣子。

```tsx
// src/routes/posts/index.ts
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/')({
  component: () => 'Posts 索引元件放在這裡!!!',
})
```

就是這樣！無需擔心定義 `getParentRoute` 函式、拼接路由樹或對元件進行程式碼分割。TanStack Router Bundler 外掛會為你處理所有這些。

TanStack Router Bundler 外掛在任何時候都不會奪走你對路由配置的控制權。它被設計為盡可能靈活，允許你以適合應用程式的方式定義路由，同時減少路由配置的樣板和複雜性。

查看[基於檔案的路由](../routing/file-based-routing.md)和[程式碼分割](../guide/code-splitting.md)的指南，以更深入地了解它們在 TanStack Router 中的運作方式。
