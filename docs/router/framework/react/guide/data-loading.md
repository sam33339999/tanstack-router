---
id: data-loading
title: 資料載入
---

資料載入是網頁應用程式的常見需求，並且與路由密切相關。當載入應用程式的頁面時，理想情況是盡早並行地獲取和完成頁面的所有非同步需求。路由器是協調這些非同步依賴的最佳位置，因為它通常是應用程式中唯一在內容渲染之前就知道使用者要去哪裡的地方。

你可能熟悉 Next.js 的 `getServerSideProps` 或 Remix/React-Router 的 `loader`。TanStack Router 具有類似的功能，可以在每個路由的基礎上並行預載入/載入資源，透過 suspense 獲取資料，使其能夠盡快渲染。

除了路由器的這些正常功能之外，TanStack Router 更進一步提供了**內建的 SWR 快取**，這是一個用於路由載入器的長期記憶體內快取層。這意味著你可以使用 TanStack Router 來預載入路由的資料，使其能夠即時載入，或者暫時快取先前訪問過的路由資料以便稍後再次使用。

## 路由載入生命週期

每次偵測到 URL/歷史記錄更新時，路由器會執行以下順序：

- 路由匹配（由上而下）
  - `route.params.parse`
  - `route.validateSearch`
- 路由預載入（串列）
  - `route.beforeLoad`
  - `route.onError`
    - `route.errorComponent` / `parentRoute.errorComponent` / `router.defaultErrorComponent`
- 路由載入（並行）
  - `route.component.preload?`
  - `route.loader`
    - `route.pendingComponent`（選用）
    - `route.component`
  - `route.onError`
    - `route.errorComponent` / `parentRoute.errorComponent` / `router.defaultErrorComponent`

## 要使用路由器快取還是不使用？

TanStack 的路由器快取很有可能適合大多數小型到中型應用程式，但重要的是要了解使用它與使用更強大的快取解決方案（如 TanStack Query）之間的權衡：

TanStack 路由器快取的優點：

- 內建、易於使用、無額外依賴
- 在每個路由的基礎上處理去重、預載入、載入、過期重新驗證、背景重新獲取
- 粗粒度失效（一次使所有路由和快取失效）
- 自動垃圾回收
- 非常適合路由之間共享資料較少的應用程式
- 對 SSR 來說「開箱即用」

TanStack 路由器快取的缺點：

- 沒有持久化適配器/模型
- 路由之間沒有共享快取/去重
- 沒有內建的變更 API（許多範例中提供了基本的 `useMutation` hook，對於許多使用情境可能已足夠）
- 沒有內建的快取級別樂觀更新 API（你仍然可以使用類似 `useMutation` hook 的臨時狀態在元件級別實現這一點）

> [!TIP]
> 如果你馬上就知道想要或需要使用更強大的東西，如 TanStack Query，請跳到[外部資料載入](../external-data-loading.md)指南。

## 使用路由器快取

路由器快取是內建的，就像從任何路由的 `loader` 函式返回資料一樣簡單。讓我們來學習如何使用！

## 路由 `loader`

當載入路由匹配時，會呼叫路由 `loader` 函式。它們會以單一參數呼叫，該參數是一個包含許多有用屬性的物件。我們稍後會介紹這些屬性，但首先，讓我們看一個路由 `loader` 函式的範例：

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
})
```

## `loader` 參數

`loader` 函式接收一個包含以下屬性的物件：

- `abortController` - 路由的 abortController。當路由卸載或路由不再相關且當前 `loader` 函式的調用變得過時時，它的訊號會被取消。
- `cause` - 當前路由匹配的原因。可以是以下其中之一：
  - `enter` - 當路由在先前位置未匹配後被匹配並載入時。
  - `preload` - 當路由正在預載入時。
  - `stay` - 當路由在先前位置被匹配後再次被匹配並載入時。
- `context` - 路由的上下文物件，是以下內容的合併聯集：
  - 父路由上下文
  - 由 `beforeLoad` 選項提供的此路由上下文
- `deps` - 從 `Route.loaderDeps` 函式返回的物件值。如果未定義 `Route.loaderDeps`，則會提供一個空物件。
- `location` - 當前位置
- `params` - 路由的路徑參數
- `parentMatchPromise` - `Promise<RouteMatch>`（根路由為 `undefined`）
- `preload` - 布林值，當路由正在預載入而不是載入時為 `true`
- `route` - 路由本身

使用這些參數，我們可以做很多很酷的事情，但首先，讓我們看看如何控制它以及何時呼叫 `loader` 函式。

## 從 `loader` 消費資料

要從 `loader` 消費資料，請使用在 Route 物件上定義的 `useLoaderData` hook。

```tsx
const posts = Route.useLoaderData()
```

如果你無法直接存取路由物件（即你在當前路由的元件樹深處），你可以使用 `getRouteApi` 來存取相同的 hook（以及 Route 物件上的其他 hook）。這應該優於匯入 Route 物件，因為後者可能會產生循環依賴。

```tsx
import { getRouteApi } from '@tanstack/react-router'

// 在你的元件中

const routeApi = getRouteApi('/posts')
const data = routeApi.useLoaderData()
```

## 基於依賴的過期即重新驗證快取

TanStack Router 為路由載入器提供了內建的過期即重新驗證（Stale-While-Revalidate）快取層，該快取層以路由的依賴項作為鍵值：

- 路由完全解析的路徑名
  - 例如 `/posts/1` 與 `/posts/2`
- 由 `loaderDeps` 選項提供的任何額外依賴項
  - 例如 `loaderDeps: ({ search: { pageIndex, pageSize } }) => ({ pageIndex, pageSize })`

使用這些依賴項作為鍵值，TanStack Router 會快取從路由的 `loader` 函式返回的資料，並使用它來滿足相同路由匹配的後續請求。這意味著如果路由的資料已經在快取中，它將立即返回，然後**可能**會在背景中根據資料的「新鮮度」重新獲取。

### 關鍵選項

為了控制路由器的依賴項和「新鮮度」，TanStack Router 提供了大量選項來控制路由載入器的鍵值和快取行為。讓我們按照你最可能使用它們的順序來看看：

- `routeOptions.loaderDeps`
  - 一個函式，為你提供路由器的搜尋參數，並返回一個依賴項物件，供你的 `loader` 函式使用。當這些依賴項在導航之間發生變化時，無論 `staleTime` 如何設定，都會導致路由重新載入。依賴項使用深度相等檢查進行比較。
- `routeOptions.staleTime`
- `routerOptions.defaultStaleTime`
  - 嘗試載入時，路由資料應被視為新鮮的毫秒數。
- `routeOptions.preloadStaleTime`
- `routerOptions.defaultPreloadStaleTime`
  - 嘗試預載入時，路由資料應被視為新鮮的毫秒數。
- `routeOptions.gcTime`
- `routerOptions.defaultGcTime`
  - 路由資料在被垃圾回收之前應保留在快取中的毫秒數。
- `routeOptions.shouldReload`
  - 一個函式，接收與 `beforeLoad` 和 `loaderContext` 相同的參數，並返回一個布林值，指示路由是否應重新載入。除了 `staleTime` 和 `loaderDeps` 之外，這提供了另一層控制路由何時應重新載入的能力，並可用於實現類似 Remix 的 `shouldLoad` 選項的模式。

### ⚠️ 一些重要的預設值

- 預設情況下，`staleTime` 設定為 `0`，這意味著路由的資料將始終被視為過期，並且在路由重新匹配時總是會在背景中重新載入。
- 預設情況下，先前預載入的路由被認為在 **30 秒**內是新鮮的。這意味著如果一個路由被預載入，然後在 30 秒內再次預載入，第二次預載入將被忽略。這可以防止不必要的預載入發生得太頻繁。**當路由正常載入時，使用標準的 `staleTime`。**
- 預設情況下，`gcTime` 設定為 **30 分鐘**，這意味著任何在 30 分鐘內未被存取的路由資料都將被垃圾回收並從快取中移除。
- `router.invalidate()` 將強制所有活動路由立即重新載入其載入器，並將每個快取路由的資料標記為過期。

### 使用 `loaderDeps` 存取搜尋參數

想像一個 `/posts` 路由透過搜尋參數 `offset` 和 `limit` 支援分頁。為了讓快取能夠唯一地儲存這些資料，我們需要透過 `loaderDeps` 函式存取這些搜尋參數。透過明確識別它們，每個具有不同 `offset` 和 `limit` 的 `/posts` 路由匹配就不會混淆！

一旦我們設定了這些依賴項，當依賴項發生變化時，路由將始終重新載入。

```tsx
// /routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loaderDeps: ({ search: { offset, limit } }) => ({ offset, limit }),
  loader: ({ deps: { offset, limit } }) =>
    fetchPosts({
      offset,
      limit,
    }),
})
```

### 使用 `staleTime` 控制資料被視為新鮮的時間長度

預設情況下，導航的 `staleTime` 設定為 `0` 毫秒（預載入為 30 秒），這意味著路由的資料將始終被視為過期，並且在路由匹配和導航時總是會在背景中重新載入。

**這對於大多數使用情境來說是一個很好的預設值，但你可能會發現某些路由資料更加靜態或載入成本較高。** 在這些情況下，你可以使用 `staleTime` 選項來控制路由資料在導航時被視為新鮮的時間長度。讓我們看一個範例：

```tsx
// /routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  // 將路由的資料視為新鮮 10 秒
  staleTime: 10_000,
})
```

透過將 `10_000` 傳遞給 `staleTime` 選項，我們告訴路由器將路由的資料視為新鮮 10 秒。這意味著如果使用者在最後一次載入器結果的 10 秒內從 `/about` 導航到 `/posts`，路由的資料將不會重新載入。如果使用者在 10 秒後從 `/about` 導航到 `/posts`，路由的資料將在**背景中**重新載入。

## 關閉過期即重新驗證快取

要停用路由的過期即重新驗證快取，請將 `staleTime` 選項設定為 `Infinity`：

```tsx
// /routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  staleTime: Infinity,
})
```

你甚至可以透過在路由器上設定 `defaultStaleTime` 選項來為所有路由關閉此功能：

```tsx
const router = createRouter({
  routeTree,
  defaultStaleTime: Infinity,
})
```

## 使用 `shouldReload` 和 `gcTime` 選擇退出快取

與 Remix 的預設功能類似，你可能想要設定路由僅在進入時或當關鍵載入器依賴項變更時才載入。你可以透過結合使用 `gcTime` 選項和 `shouldReload` 選項來實現這一點，`shouldReload` 接受一個 `boolean` 值或一個函式，該函式接收與 `beforeLoad` 和 `loaderContext` 相同的參數，並返回一個布林值，指示路由是否應重新載入。

```tsx
// /routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loaderDeps: ({ search: { offset, limit } }) => ({ offset, limit }),
  loader: ({ deps }) => fetchPosts(deps),
  // 在路由卸載後不快取此路由的資料
  gcTime: 0,
  // 僅在使用者導航到該路由或依賴項變更時重新載入路由
  shouldReload: false,
})
```

### 選擇退出快取但仍然預載入

即使你選擇退出路由資料的短期快取，你仍然可以獲得預載入的好處！使用上述設定，預載入仍然會「正常運作」，使用預設的 `preloadGcTime`。這意味著如果路由被預載入，然後導航到該路由，路由的資料將被視為新鮮且不會重新載入。

要選擇退出預載入，請不要透過 `routerOptions.defaultPreload` 或 `routeOptions.preload` 選項開啟它。

## 將所有載入器事件傳遞給外部快取

我們在[外部資料載入](../external-data-loading.md)頁面中詳細說明了這個使用案例，但如果你想使用像 TanStack Query 這樣的外部快取，你可以透過將所有載入器事件傳遞給你的外部快取來實現。只要你使用預設值，你唯一需要做的更改就是將路由器上的 `defaultPreloadStaleTime` 選項設定為 `0`：

```tsx
const router = createRouter({
  routeTree,
  defaultPreloadStaleTime: 0,
})
```

這將確保每次預載入、載入和重新載入事件都會觸發你的 `loader` 函式，然後可以由你的外部快取處理和去重。

## 使用路由器上下文

傳遞給 `loader` 函式的 `context` 參數是一個包含以下內容的合併聯集的物件：

- 父路由上下文
- 由 `beforeLoad` 選項提供的此路由上下文

從路由器的最頂層開始，你可以透過 `context` 選項將初始上下文傳遞給路由器。此上下文將可用於路由器中的所有路由，並在匹配時被每個路由複製和擴展。這是透過 `beforeLoad` 選項將上下文傳遞給路由來實現的。此上下文將可用於路由的所有子路由。最終的上下文將可用於路由的 `loader` 函式。

在此範例中，我們將在路由上下文中建立一個函式來獲取貼文，然後在我們的 `loader` 函式中使用它。

> 🧠 上下文是依賴注入的強大工具。你可以使用它將服務、hook 和其他物件注入到你的路由器和路由中。你還可以使用路由的 `beforeLoad` 選項在每個路由的路由樹中累加傳遞資料。

- `/utils/fetchPosts.tsx`

```tsx
export const fetchPosts = async () => {
  const res = await fetch(`/api/posts?page=${pageIndex}`)
  if (!res.ok) throw new Error('Failed to fetch posts')
  return res.json()
}
```

- `/routes/__root.tsx`

```tsx
import { createRootRouteWithContext } from '@tanstack/react-router'

// 使用 createRootRouteWithContext<{...}>() 函式建立一個根路由，並傳遞你希望在路由器上下文中可用的任何類型。
export const Route = createRootRouteWithContext<{
  fetchPosts: typeof fetchPosts
}>()() // 注意：雙重呼叫是故意的，因為 createRootRouteWithContext 是一個工廠函式 ;)
```

- `/routes/posts.tsx`

```tsx
import { createFileRoute } from '@tanstack/react-router'

// 請注意我們的 postsRoute 如何引用上下文來獲取我們的 fetchPosts 函式
// 這對於在路由器和路由之間進行依賴注入來說是一個強大的工具。
export const Route = createFileRoute('/posts')({
  loader: ({ context: { fetchPosts } }) => fetchPosts(),
})
```

- `/router.tsx`

```tsx
import { routeTree } from './routeTree.gen'

// 使用你的 routerContext 建立一個新的路由器
// 這將要求你滿足 routerContext 的類型要求
const router = createRouter({
  routeTree,
  context: {
    // 將 fetchPosts 函式提供給路由器上下文
    fetchPosts,
  },
})
```

## 使用路徑參數

要在 `loader` 函式中使用路徑參數，請透過函式參數的 `params` 屬性存取它們。以下是一個範例：

```tsx
// routes/posts.$postId.tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: ({ params: { postId } }) => fetchPostById(postId),
})
```

## 使用路由上下文

將全域上下文傳遞給路由器很好，但如果你想提供特定於路由的上下文怎麼辦？這就是 `beforeLoad` 選項的用武之地。`beforeLoad` 選項是一個函式，在嘗試載入路由之前執行，並接收與 `loader` 相同的參數。除了能夠重新導向潛在匹配、阻止載入器請求等功能外，它還可以返回一個物件，該物件將合併到路由的上下文中。讓我們看一個範例，我們透過 `beforeLoad` 選項將一些資料注入到我們的路由上下文中：

```tsx
// /routes/posts.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts')({
  // 將 fetchPosts 函式傳遞給路由上下文
  beforeLoad: () => ({
    fetchPosts: () => console.info('foo'),
  }),
  loader: ({ context: { fetchPosts } }) => {
    console.info(fetchPosts()) // 'foo'

    // ...
  },
})
```

## 在載入器中使用搜尋參數

> ❓ 但是等等 Tanner... 我的搜尋參數在哪裡？！

你可能會在這裡疑惑為什麼 `search` 不能直接在 `loader` 函式的參數中使用。我們有意這樣設計以幫助你成功。讓我們看看原因：

- 在載入器函式中使用搜尋參數是一個很好的指標，表明這些搜尋參數也應該用於唯一識別正在載入的資料。例如，你可能有一個使用搜尋參數（如 `pageIndex`）的路由，該參數唯一標識路由匹配中保存的資料。或者，想像一個 `/users/user` 路由使用搜尋參數 `userId` 來識別應用程式中的特定使用者，你可能會這樣建模你的 URL：`/users/user?userId=123`。這意味著你的 `user` 路由需要一些額外的幫助來識別特定使用者。
- 在載入器函式中直接存取搜尋參數可能會導致快取和預載入中的錯誤，其中載入的資料對於當前 URL 路徑名和搜尋參數而言並不唯一。例如，你可能會要求你的 `/posts` 路由預載入第 2 頁的結果，但如果沒有在路由設定中區分頁面，你最終會在 `/posts` 或 `?page=1` 畫面上獲取、儲存和顯示第 2 頁的資料，而不是在背景中預載入它！
- 在搜尋參數和載入器函式之間設置一個閾值允許路由器理解你的依賴項和反應性。

```tsx
// /routes/users.user.tsx
export const Route = createFileRoute('/users/user')({
  validateSearch: (search) =>
    search as {
      userId: string
    },
  loaderDeps: ({ search: { userId } }) => ({
    userId,
  }),
  loader: async ({ deps: { userId } }) => getUser(userId),
})
```

### 透過 `routeOptions.loaderDeps` 存取搜尋參數

```tsx
// /routes/posts.tsx
export const Route = createFileRoute('/posts')({
  // 使用 zod 驗證和解析搜尋參數
  validateSearch: z.object({
    offset: z.number().int().nonnegative().catch(0),
  }),
  // 透過 loaderDeps 函式將 offset 傳遞給你的載入器依賴項
  loaderDeps: ({ search: { offset } }) => ({ offset }),
  // 在載入器函式中使用上下文中的 offset
  loader: async ({ deps: { offset } }) =>
    fetchPosts({
      offset,
    }),
})
```

## 使用中止訊號

`loader` 函式的 `abortController` 屬性是一個 [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)。當路由卸載或 `loader` 呼叫變得過時時，其訊號會被取消。這對於在路由卸載或路由參數變更時取消網路請求很有用。以下是將其與 fetch 呼叫一起使用的範例：

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: ({ abortController }) =>
    fetchPosts({
      // 將此傳遞給底層的 fetch 呼叫或任何支援訊號的東西
      signal: abortController.signal,
    }),
})
```

## 使用 `preload` 旗標

`loader` 函式的 `preload` 屬性是一個布林值，當路由正在預載入而不是載入時為 `true`。某些資料載入庫可能會以不同於標準 fetch 的方式處理預載入，因此你可能希望將 `preload` 傳遞給你的資料載入庫，或使用它來執行適當的資料載入邏輯：

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: async ({ preload }) =>
    fetchPosts({
      maxAge: preload ? 10_000 : 0, // 預載入應該保留更長時間
    }),
})
```

## 處理緩慢的載入器

理想情況下，大多數路由載入器可以在短時間內解析其資料，無需渲染佔位符旋轉器，只需依賴 suspense 在完全準備好時渲染下一個路由。然而，當渲染路由元件所需的關鍵資料很慢時，你有 2 個選擇：

- 將快速和慢速資料拆分為單獨的 Promise，並將慢速資料 `defer` 到快速資料載入之後（請參閱[延遲資料載入](../deferred-data-loading.md)指南）。
- 在樂觀的 suspense 閾值之後顯示待處理元件，直到所有資料準備就緒（見下文）。

## 顯示待處理元件

**預設情況下，TanStack Router 將為需要超過 1 秒才能解析的載入器顯示待處理元件。** 這是一個樂觀閾值，可以透過以下方式設定：

- `routeOptions.pendingMs` 或
- `routerOptions.defaultPendingMs`

當超過待處理時間閾值時，路由器將渲染路由的 `pendingComponent` 選項（如果已設定）。

## 避免待處理元件閃爍

如果你正在使用待處理元件，你最不希望的就是達到待處理時間閾值，然後資料立即解析，導致待處理元件出現刺眼的閃爍。為了避免這種情況，**TanStack Router 預設會將你的待處理元件至少顯示 500 毫秒**。這是一個樂觀閾值，可以透過以下方式設定：

- `routeOptions.pendingMinMs` 或
- `routerOptions.defaultPendingMinMs`

## 處理錯誤

TanStack Router 提供了幾種方法來處理在路由載入生命週期中發生的錯誤。讓我們來看看它們。

### 使用 `routeOptions.onError` 處理錯誤

`routeOptions.onError` 選項是一個函式，在路由載入期間發生錯誤時呼叫。

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  onError: ({ error }) => {
    // 記錄錯誤
    console.error(error)
  },
})
```

### 使用 `routeOptions.onCatch` 處理錯誤

`routeOptions.onCatch` 選項是一個函式，當路由器的 CatchBoundary 捕獲到錯誤時呼叫。

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  onCatch: ({ error, errorInfo }) => {
    // 記錄錯誤
    console.error(error)
  },
})
```

### 使用 `routeOptions.errorComponent` 處理錯誤

`routeOptions.errorComponent` 選項是一個元件，在路由載入或渲染生命週期期間發生錯誤時渲染。它使用以下 props 渲染：

- `error` - 發生的錯誤
- `reset` - 一個重置內部 `CatchBoundary` 的函式

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  errorComponent: ({ error }) => {
    // 渲染錯誤訊息
    return <div>{error.message}</div>
  },
})
```

`reset` 函式可用於允許使用者重試渲染錯誤邊界的正常子元件：

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  errorComponent: ({ error, reset }) => {
    return (
      <div>
        {error.message}
        <button
          onClick={() => {
            // 重置路由器錯誤邊界
            reset()
          }}
        >
          retry
        </button>
      </div>
    )
  },
})
```

如果錯誤是路由載入的結果，你應該改為呼叫 `router.invalidate()`，它將協調路由器重新載入和錯誤邊界重置：

```tsx
// routes/posts.tsx
export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  errorComponent: ({ error, reset }) => {
    const router = useRouter()

    return (
      <div>
        {error.message}
        <button
          onClick={() => {
            // 使路由失效以重新載入載入器，這也將重置錯誤邊界
            router.invalidate()
          }}
        >
          retry
        </button>
      </div>
    )
  },
})
```

### 使用預設的 `ErrorComponent`

TanStack Router 提供了一個預設的 `ErrorComponent`，在路由載入或渲染生命週期期間發生錯誤時渲染。如果你選擇覆蓋路由的錯誤元件，明智的做法仍然是始終使用預設的 `ErrorComponent` 回退渲染任何未捕獲的錯誤：

```tsx
// routes/posts.tsx
import { createFileRoute, ErrorComponent } from '@tanstack/react-router'

export const Route = createFileRoute('/posts')({
  loader: () => fetchPosts(),
  errorComponent: ({ error }) => {
    if (error instanceof MyCustomError) {
      // 渲染自訂錯誤訊息
      return <div>{error.message}</div>
    }

    // 回退到預設的 ErrorComponent
    return <ErrorComponent error={error} />
  },
})
```
