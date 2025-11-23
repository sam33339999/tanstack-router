---
title: 歷史類型
---

雖然使用 TanStack Router 不需要了解 `@tanstack/history` API 本身，但了解它的運作方式是個好主意。在底層，TanStack Router 需要並使用一個 `history` 抽象來管理路由歷史。

如果你不建立歷史實例，當路由器初始化時，會為你建立一個面向瀏覽器的此 API 實例。如果你需要特殊的歷史 API 類型，你可以使用 `@tanstack/history` 套件來建立你自己的：

- `createBrowserHistory`：預設的歷史類型。
- `createHashHistory`：使用 hash 來追蹤歷史的歷史類型。
- `createMemoryHistory`：將歷史保留在記憶體中的歷史類型。

一旦你有了歷史實例，你可以將它傳遞給 `Router` 建構函式：

```ts
import { createMemoryHistory, createRouter } from '@tanstack/react-router'

const memoryHistory = createMemoryHistory({
  initialEntries: ['/'], // 傳遞你的初始 url
})

const router = createRouter({ routeTree, history: memoryHistory })
```

## 瀏覽器路由

`createBrowserHistory` 是預設的歷史類型。它使用瀏覽器的歷史 API 來管理瀏覽器歷史。

## Hash 路由

如果你的伺服器不支援對 HTTP 請求重寫到 index.html（以及其他沒有伺服器的環境），Hash 路由可能會有所幫助。

```ts
import { createHashHistory, createRouter } from '@tanstack/react-router'

const hashHistory = createHashHistory()

const router = createRouter({ routeTree, history: hashHistory })
```

## 記憶體路由

記憶體路由在非瀏覽器環境中很有用，或者當你不希望元件與 URL 互動時。

```ts
import { createMemoryHistory, createRouter } from '@tanstack/react-router'

const memoryHistory = createMemoryHistory({
  initialEntries: ['/'], // 傳遞你的初始 url
})

const router = createRouter({ routeTree, history: memoryHistory })
```

有關伺服器端渲染在伺服器上的使用，請參閱 [SSR 指南](../ssr.md#server-history)。
