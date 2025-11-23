---
title: 找不到頁面的錯誤處理
---

> ⚠️ 本頁介紹較新的 `notFound` 函式和 `notFoundComponent` API 來處理找不到頁面的錯誤。`NotFoundRoute` 路由已被棄用，並將在未來版本中移除。更多資訊請參閱[從 `NotFoundRoute` 遷移](#migrating-from-notfoundroute)。

## 概述

在 TanStack Router 中，找不到頁面的錯誤有兩種用途：

- **不符合的路由路徑**：當路徑不符合任何已知的路由匹配模式**或**部分符合路由但帶有額外的路徑段時
  - 當路徑不符合任何已知的路由匹配模式時，**router** 會自動拋出找不到頁面的錯誤
  - 如果 router 的 `notFoundMode` 設定為 `fuzzy`，則最近的具有 `notFoundComponent` 的父路由將處理該錯誤。如果 router 的 `notFoundMode` 設定為 `root`，則根路由將處理該錯誤。
  - 範例：
    - 嘗試存取 `/users` 但不存在 `/users` 路由
    - 嘗試存取 `/posts/1/edit` 但路由樹只處理 `/posts/$postId`
- **缺少資源**：當找不到資源時，例如具有指定 ID 的文章或任何不可用或不存在的非同步資料
  - **您，也就是開發者**必須在找不到資源時拋出找不到頁面的錯誤。這可以在 `beforeLoad` 或 `loader` 函式中使用 `notFound` 工具來完成。
  - 將由最近的具有 `notFoundComponent` 的父路由（當在 `loader` 中呼叫 `notFound` 時）或根路由處理。
  - 範例：
    - 嘗試存取 `/posts/1` 但 ID 為 1 的文章不存在
    - 嘗試存取 `/docs/path/to/document` 但文件不存在

在底層實作中，這兩種情況都是使用相同的 `notFound` 函式和 `notFoundComponent` API 來實現的。

## `notFoundMode` 選項

當 TanStack Router 遇到不符合任何已知路由模式**或**部分符合路由模式但帶有額外尾隨路徑段的**路徑名稱**時，它會自動拋出找不到頁面的錯誤。

根據 `notFoundMode` 選項，router 將以不同方式處理這些自動錯誤：

- ["fuzzy" 模式](#notfoundmode-fuzzy)（預設）：router 會智能地找到最接近的適合路由並顯示 `notFoundComponent`。
- ["root" 模式](#notfoundmode-root)：所有找不到頁面的錯誤都將由根路由的 `notFoundComponent` 處理，無論最近的匹配路由為何。

### `notFoundMode: 'fuzzy'`

預設情況下，router 的 `notFoundMode` 設定為 `fuzzy`，這表示如果路徑名稱不符合任何已知路由，router 將嘗試使用最接近的具有子路由（或 outlet）和已設定找不到頁面元件的匹配路由。

> **❓ 為什麼這是預設設定？** 模糊匹配可以盡可能保留父層級的佈局給使用者，讓他們根據原本預期到達的位置獲得更多上下文，以便導航到有用的位置。

使用以下標準來找到最近的適合路由：

- 路由必須有子路由，因此有 `Outlet` 來渲染 `notFoundComponent`
- 路由必須設定了 `notFoundComponent`，或 router 必須設定了 `defaultNotFoundComponent`

例如，考慮以下路由樹：

- `__root__`（已設定 `notFoundComponent`）
  - `posts`（已設定 `notFoundComponent`）
    - `$postId`（已設定 `notFoundComponent`）

如果提供路徑 `/posts/1/edit`，將會渲染以下元件結構：

- `<Root>`
  - `<Posts>`
    - `<Posts.notFoundComponent>`

`posts` 路由的 `notFoundComponent` 將被渲染，因為它是**最近的具有子路由（因此有 outlet）和已設定 `notFoundComponent` 的適合父路由**。

### `notFoundMode: 'root'`

當 `notFoundMode` 設定為 `root` 時，所有找不到頁面的錯誤都將由根路由的 `notFoundComponent` 處理，而不是從最近的模糊匹配路由向上冒泡。

例如，考慮以下路由樹：

- `__root__`（已設定 `notFoundComponent`）
  - `posts`（已設定 `notFoundComponent`）
    - `$postId`（已設定 `notFoundComponent`）

如果提供路徑 `/posts/1/edit`，將會渲染以下元件結構：

- `<Root>`
  - `<Root.notFoundComponent>`

`__root__` 路由的 `notFoundComponent` 將被渲染，因為 `notFoundMode` 設定為 `root`。

## 設定路由的 `notFoundComponent`

要處理兩種類型的找不到頁面錯誤，您可以將 `notFoundComponent` 附加到路由。當拋出找不到頁面的錯誤時，將渲染此元件。

例如，為 `/settings` 路由設定 `notFoundComponent` 來處理不存在的設定頁面：

```tsx
export const Route = createFileRoute('/settings')({
  component: () => {
    return (
      <div>
        <p>Settings page</p>
        <Outlet />
      </div>
    )
  },
  notFoundComponent: () => {
    return <p>This setting page doesn't exist!</p>
  },
})
```

或者為 `/posts/$postId` 路由設定 `notFoundComponent` 來處理不存在的文章：

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params: { postId } }) => {
    const post = await getPost(postId)
    if (!post) throw notFound()
    return { post }
  },
  component: ({ post }) => {
    return (
      <div>
        <h1>{post.title}</h1>
        <p>{post.body}</p>
      </div>
    )
  },
  notFoundComponent: () => {
    return <p>Post not found!</p>
  },
})
```

## 預設的全域找不到頁面處理

您可能希望為應用程式中所有具有子路由的路由提供一個預設的找不到頁面元件。

> 為什麼只針對有子路由的路由？**葉節點路由（沒有子路由的路由）永遠不會渲染 `Outlet`，因此無法處理找不到頁面的錯誤。**

要做到這一點，請將 `defaultNotFoundComponent` 傳遞給 `createRouter` 函式：

```tsx
const router = createRouter({
  defaultNotFoundComponent: () => {
    return (
      <div>
        <p>Not found!</p>
        <Link to="/">Go home</Link>
      </div>
    )
  },
})
```

## 拋出您自己的 `notFound` 錯誤

您可以在 loader 方法和元件中使用 `notFound` 函式手動拋出找不到頁面的錯誤。當您需要表示找不到資源時，這非常有用。

`notFound` 函式的運作方式類似於 `redirect` 函式。要造成找不到頁面的錯誤，您可以**拋出一個 `notFound()`**。

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params: { postId } }) => {
    // 如果文章不存在則回傳 `null`
    const post = await getPost(postId)
    if (!post) {
      throw notFound()
      // 或者，您可以讓 notFound 函式拋出錯誤：
      // notFound({ throw: true })
    }
    // 在這裡保證 Post 已定義，因為我們拋出了錯誤
    return { post }
  },
})
```

上述的找不到頁面錯誤將由同一路由或最近的父路由處理，該路由必須設定了 `notFoundComponent` 路由選項或 `defaultNotFoundComponent` router 選項。

如果找不到路由或任何適合的父路由來處理錯誤，根路由將使用 TanStack Router 的**極其基本（且刻意不理想的）**預設找不到頁面元件來處理它，該元件只是簡單地渲染 `<p>Not Found</p>`。強烈建議至少在根路由上附加一個 `notFoundComponent`，或設定一個全域的 `defaultNotFoundComponent` 來處理找不到頁面的錯誤。

> ⚠️ 在 beforeLoad 方法中拋出 notFound 錯誤將始終觸發 \_\_root 的 notFoundComponent。由於 beforeLoad 方法在路由 loader 方法之前執行，因此無法保證在拋出錯誤之前佈局所需的任何資料已成功載入。

## 指定哪些路由處理找不到頁面的錯誤

有時您可能想在特定的父路由上觸發找不到頁面的錯誤，並繞過正常的找不到頁面元件傳播。要做到這一點，請將路由 ID 傳遞給 `notFound` 函式中的 `route` 選項。

```tsx
// _pathlessLayout.tsx
export const Route = createFileRoute('/_pathlessLayout')({
  // 這將會被渲染
  notFoundComponent: () => {
    return <p>Not found (in _pathlessLayout)</p>
  },
  component: () => {
    return (
      <div>
        <p>This is a pathless layout route!</p>
        <Outlet />
      </div>
    )
  },
})

// _pathlessLayout/route-a.tsx
export const Route = createFileRoute('/_pathless/route-a')({
  loader: async () => {
    // 這將使 LayoutRoute 處理找不到頁面的錯誤
    throw notFound({ routeId: '/_pathlessLayout' })
    //                      ^^^^^^^^^ 這將從已註冊的 router 中自動完成
  },
  // 這不會被渲染
  notFoundComponent: () => {
    return <p>Not found (in _pathlessLayout/route-a)</p>
  },
})
```

### 手動指定根路由

您也可以透過將匯出的 `rootRouteId` 變數傳遞給 `notFound` 函式的 `route` 屬性來指定根路由：

```tsx
import { rootRouteId } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params: { postId } }) => {
    const post = await getPost(postId)
    if (!post) throw notFound({ routeId: rootRouteId })
    return { post }
  },
})
```

### 在元件中拋出找不到頁面的錯誤

您也可以在元件中拋出找不到頁面的錯誤。然而，**建議在 loader 方法中拋出找不到頁面的錯誤，而不是在元件中，以便正確地型別化 loader 資料並防止閃爍。**

TanStack Router 公開了一個類似於 `CatchBoundary` 的 `CatchNotFound` 元件，可用於捕獲元件中的找不到頁面錯誤並相應地顯示 UI。

### 在 `notFoundComponent` 中載入資料

`notFoundComponent` 在資料載入方面是一個特殊情況。**`SomeRoute.useLoaderData` 可能不會被定義，這取決於您嘗試存取的路由以及拋出找不到頁面錯誤的位置**。然而，`Route.useParams`、`Route.useSearch`、`Route.useRouteContext` 等將回傳一個已定義的值。

**如果您需要將不完整的 loader 資料傳遞給 `notFoundComponent`，**請透過 `notFound` 函式中的 `data` 選項傳遞資料，並在 `notFoundComponent` 中驗證它。

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params: { postId } }) => {
    const post = await getPost(postId)
    if (!post)
      throw notFound({
        // 將一些資料轉發給 notFoundComponent
        // data: someIncompleteLoaderData
      })
    return { post }
  },
  // 當呼叫 `notFound` 時，透過 `data` 選項將 `data: unknown` 傳遞給元件
  notFoundComponent: ({ data }) => {
    // ❌ useLoaderData 在這裡無效：const { post } = Route.useLoaderData()

    // ✅:
    const { postId } = Route.useParams()
    const search = Route.useSearch()
    const context = Route.useRouteContext()

    return <p>Post with id {postId} not found!</p>
  },
})
```

## 與 SSR 一起使用

更多資訊請參閱 [SSR 指南](../ssr.md)。

## 從 `NotFoundRoute` 遷移

`NotFoundRoute` API 已被棄用，改為使用 `notFoundComponent`。`NotFoundRoute` API 將在未來版本中移除。

**當使用 `NotFoundRoute` 時，`notFound` 函式和 `notFoundComponent` 將無法運作。**

主要差異如下：

- `NotFoundRoute` 是一個需要在其父路由上有 `<Outlet>` 才能渲染的路由。`notFoundComponent` 是一個可以附加到任何路由的元件。
- 使用 `NotFoundRoute` 時，您無法使用佈局。`notFoundComponent` 可以與佈局一起使用。
- 使用 `notFoundComponent` 時，路徑匹配是嚴格的。這意味著如果您有一個路由在 `/post/$postId`，當您嘗試存取 `/post/1/2/3` 時將拋出找不到頁面的錯誤。使用 `NotFoundRoute` 時，`/post/1/2/3` 將匹配 `NotFoundRoute`，並且只有在有 `<Outlet>` 時才會渲染它。

要從 `NotFoundRoute` 遷移到 `notFoundComponent`，您只需要進行一些更改：

```tsx
// router.tsx
import { createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen.'
- import { notFoundRoute } from './notFoundRoute'  // [!code --]

export const router = createRouter({
  routeTree,
- notFoundRoute // [!code --]
})

// routes/__root.tsx
import { createRootRoute } from '@tanstack/react-router'

export const Route = createRootRoute({
  // ...
+ notFoundComponent: () => {  // [!code ++]
+   return <p>Not found!</p>  // [!code ++]
+ } // [!code ++]
})
```

重要更改：

- 在根路由上新增 `notFoundComponent` 以進行全域找不到頁面處理。
  - 您也可以在路由樹中的任何其他路由上新增 `notFoundComponent`，以處理該特定路由的找不到頁面錯誤。
- `notFoundComponent` 不支援渲染 `<Outlet>`。
