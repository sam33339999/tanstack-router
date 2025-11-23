---
title: 程式碼分割
---

程式碼分割和延遲載入是一種強大的技術，可以改善應用程式的打包大小和載入效能。

- 減少初始頁面載入時需要載入的程式碼量
- 程式碼在需要時才按需載入
- 產生更多較小的程式碼區塊，瀏覽器可以更容易快取

## TanStack Router 如何分割程式碼？

TanStack Router 將程式碼分為兩類：

- **關鍵路由設定** - 渲染當前路由並盡早啟動資料載入流程所需的程式碼。
  - 路徑解析/序列化
  - 搜尋參數驗證
  - 載入器、Before Load
  - 路由上下文
  - 靜態資料
  - 連結
  - 腳本
  - 樣式
  - 其他未列出的所有路由設定

- **非關鍵/延遲路由設定** - 匹配路由時不需要的程式碼，可以按需載入。
  - 路由元件
  - 錯誤元件
  - 等待中元件
  - 找不到元件

> 🧠 **為什麼不分割載入器？**
>
> - 載入器本身已經是一個非同步邊界，因此你需要雙倍的代價來獲取程式碼區塊_並且_等待載入器執行。
> - 分類來說，載入器比元件更不可能造成較大的打包大小。
> - 載入器是路由最重要的可預載資源之一，特別是當你使用預設的預載意圖（例如懸停在連結上）時，因此載入器必須在沒有額外非同步開銷的情況下可用。
>
>   了解分割載入器的缺點後，如果你仍然想這麼做，請前往[資料載入器分割](#data-loader-splitting)章節。

## 將路由檔案封裝到目錄中

由於 TanStack Router 的檔案型路由系統設計為支援扁平和巢狀檔案結構，因此可以將路由檔案封裝到單一目錄中，而無需任何額外設定。

要將路由檔案封裝到目錄中，請將路由檔案本身移動到與路由檔案同名的目錄中的 `.route` 檔案。

例如，如果你有一個名為 `posts.tsx` 的路由檔案，你需要建立一個名為 `posts` 的新目錄，並將 `posts.tsx` 檔案移動到該目錄中，並將其重新命名為 `route.tsx`。

**之前**

- `posts.tsx`

**之後**

- `posts`
  - `route.tsx`

## 程式碼分割的方法

TanStack Router 支援多種程式碼分割方法。如果你使用的是程式碼型路由，請跳到[程式碼型分割](#code-based-splitting)章節。

當你使用檔案型路由時，可以使用以下方法進行程式碼分割：

- [使用自動程式碼分割 ✨](#using-automatic-code-splitting)
- [使用 `.lazy.tsx` 後綴](#using-the-lazytsx-suffix)
- [使用虛擬路由](#using-virtual-routes)

## 使用自動程式碼分割✨

這是分割路由檔案最簡單且最強大的方法。

使用 `autoCodeSplitting` 功能時，TanStack Router 會根據上述非關鍵路由設定自動分割你的路由檔案。

> [!IMPORTANT]
> 自動程式碼分割功能**僅**在你使用檔案型路由搭配我們的[支援的打包工具](../../routing/file-based-routing.md#getting-started-with-file-based-routing)時可用。
> 如果你**僅**使用 CLI（`@tanstack/router-cli`），這**不會**起作用。

要啟用自動程式碼分割，你只需要在 TanStack Router 打包工具外掛的設定中加入以下內容：

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { tanstackRouter } from '@tanstack/router-plugin/vite'

export default defineConfig({
  plugins: [
    tanstackRouter({
      // ...
      autoCodeSplitting: true,
    }),
    react(), // 確保在 TanStack Router 打包工具外掛之後加入此外掛
  ],
})
```

就這樣！TanStack Router 會根據關鍵和非關鍵路由設定自動分割所有路由檔案。

如果你想要更多對程式碼分割流程的控制，請前往[自動程式碼分割](../automatic-code-splitting.md)指南以了解更多可用選項。

## 使用 `.lazy.tsx` 後綴

如果你無法使用自動程式碼分割功能，仍然可以使用 `.lazy.tsx` 後綴來分割路由檔案。這**就像將程式碼移動到帶有 `.lazy.tsx` 後綴的獨立檔案中**，並使用 `createLazyFileRoute` 函式而不是 `createFileRoute` 一樣簡單。

> [!IMPORTANT]
> `__root.tsx` 路由檔案（無論使用 `createRootRoute` 還是 `createRootRouteWithContext`）不支援程式碼分割，因為無論當前路由如何，它始終會被渲染。

以下是 `createLazyFileRoute` 支援的唯一選項：

| 匯出名稱              | 說明                                   |
| ------------------- | ------------------------------------- |
| `component`         | 為路由渲染的元件。                          |
| `errorComponent`    | 載入路由時發生錯誤時渲染的元件。                   |
| `pendingComponent`  | 路由載入時渲染的元件。                         |
| `notFoundComponent` | 拋出找不到錯誤時渲染的元件。                     |

### 使用 `.lazy.tsx` 的程式碼分割範例

當你使用 `.lazy.tsx` 時，可以將路由分割成兩個檔案以啟用程式碼分割：

**之前（單一檔案）**

```tsx
// src/routes/posts.tsx
import { createFileRoute } from '@tanstack/react-router'
import { fetchPosts } from './api'

export const Route = createFileRoute('/posts')({
  loader: fetchPosts,
  component: Posts,
})

function Posts() {
  // ...
}
```

**之後（分割成兩個檔案）**

此檔案將包含關鍵路由設定：

```tsx
// src/routes/posts.tsx

import { createFileRoute } from '@tanstack/react-router'
import { fetchPosts } from './api'

export const Route = createFileRoute('/posts')({
  loader: fetchPosts,
})
```

非關鍵路由設定放入帶有 `.lazy.tsx` 後綴的檔案中：

```tsx
// src/routes/posts.lazy.tsx
import { createLazyFileRoute } from '@tanstack/react-router'

export const Route = createLazyFileRoute('/posts')({
  component: Posts,
})

function Posts() {
  // ...
}
```

## 使用虛擬路由

你可能會遇到從路由檔案中分割出所有內容，導致檔案為空的情況！在這種情況下，只需**完全刪除路由檔案**！系統會自動為你生成一個虛擬路由，作為程式碼分割檔案的錨點。此虛擬路由將直接存在於生成的路由樹檔案中。

**之前（虛擬路由）**

```tsx
// src/routes/posts.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts')({
  // Hello?
})
```

```tsx
// src/routes/posts.lazy.tsx
import { createLazyFileRoute } from '@tanstack/react-router'

export const Route = createLazyFileRoute('/posts')({
  component: Posts,
})

function Posts() {
  // ...
}
```

**之後（虛擬路由）**

```tsx
// src/routes/posts.lazy.tsx
import { createLazyFileRoute } from '@tanstack/react-router'

export const Route = createLazyFileRoute('/posts')({
  component: Posts,
})

function Posts() {
  // ...
}
```

完成！🎉

## 程式碼型分割

如果你使用的是程式碼型路由，仍然可以使用 `Route.lazy()` 方法和 `createLazyRoute` 函式來分割路由。你需要將路由設定分成兩部分：

使用 `createLazyRoute` 函式建立延遲路由。

```tsx
// src/posts.lazy.tsx
export const Route = createLazyRoute('/posts')({
  component: MyComponent,
})

function MyComponent() {
  return <div>My Component</div>
}
```

然後，在 `app.tsx` 中的路由定義上呼叫 `.lazy` 方法，以匯入帶有非關鍵路由設定的延遲/程式碼分割路由。

```tsx
// src/app.tsx
const postsRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: '/posts',
}).lazy(() => import('./posts.lazy').then((d) => d.Route))
```

## 資料載入器分割

**警告！！！** 分割路由載入器是一個危險的做法。

它可以是減少打包大小的強大工具，但如[TanStack Router 如何分割程式碼？](#how-does-tanstack-router-split-code)章節所述，這是有代價的。

你可以使用路由的 `loader` 選項來分割資料載入邏輯。雖然此過程使得很難維護傳遞給載入器的參數的型別安全，但你始終可以使用通用的 `LoaderContext` 型別來實現大部分功能：

```tsx
import { lazyFn } from '@tanstack/react-router'

const route = createRoute({
  path: '/my-route',
  component: MyComponent,
  loader: lazyFn(() => import('./loader'), 'loader'),
})

// 在另一個檔案中...
export const loader = async (context: LoaderContext) => {
  /// ...
}
```

如果你使用的是檔案型路由，只有在使用具有自訂打包選項的[自動程式碼分割](#using-automatic-code-splitting)時，才能分割 `loader`。

## 使用 `getRouteApi` 輔助函式在其他檔案中手動存取路由 API

如你所料，將元件程式碼放在與路由不同的檔案中可能會使使用路由本身變得困難。為了解決這個問題，TanStack Router 匯出了一個方便的 `getRouteApi` 函式，你可以使用它在檔案中存取路由的型別安全 API，而無需匯入路由本身。

- `my-route.tsx`

```tsx
import { createRoute } from '@tanstack/react-router'
import { MyComponent } from './MyComponent'

const route = createRoute({
  path: '/my-route',
  loader: () => ({
    foo: 'bar',
  }),
  component: MyComponent,
})
```

- `MyComponent.tsx`

```tsx
import { getRouteApi } from '@tanstack/react-router'

const route = getRouteApi('/my-route')

export function MyComponent() {
  const loaderData = route.useLoaderData()
  //    ^? { foo: string }

  return <div>...</div>
}
```

`getRouteApi` 函式對於存取其他型別安全的 API 非常有用：

- `useLoaderData`
- `useLoaderDeps`
- `useMatch`
- `useParams`
- `useRouteContext`
- `useSearch`
