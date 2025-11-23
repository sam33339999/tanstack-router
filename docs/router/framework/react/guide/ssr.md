---
id: ssr
title: SSR
---

> [!WARNING]
> 雖然我們已盡一切努力將這些 API 與 Tanstack Start 的變更分離，但內部仍有共享的底層實作。因此，這些 API 可能會發生變更，在 Start 達到穩定狀態之前應被視為實驗性功能。

伺服器端渲染（SSR）是在伺服器上渲染元件並將 HTML 標記傳送到客戶端的過程。然後客戶端將標記注水為完全互動的元件。

通常有兩種不同的 SSR 模式需要考慮：

- 非串流 SSR
  - 整個頁面在伺服器上渲染並透過單一 HTML 請求傳送到客戶端，包括應用程式在客戶端注水所需的序列化資料。
- 串流 SSR
  - 頁面的關鍵首次繪製在伺服器上渲染並透過單一 HTML 請求傳送到客戶端，包括應用程式在客戶端注水所需的序列化資料
  - 頁面的其餘部分隨後在伺服器上渲染時串流傳送到客戶端。

本指南將說明如何使用 TanStack Router 實作這兩種 SSR 模式！

## 非串流 SSR

非串流伺服器端渲染是在伺服器上渲染整個應用程式頁面的標記並將完整的 HTML 標記（和資料）傳送到客戶端的經典過程。然後客戶端將標記注水為完全互動的應用程式。

要使用 TanStack Router 實作非串流 SSR，您需要以下工具：

- `@tanstack/react-router` 的 `RouterClient`
  - 例如 `<RouterClient router={router} />`
  - 在客戶端入口中渲染此元件將渲染您的應用程式，並自動實作 `Router` 上的 `Wrap` 元件選項
- 以及以下其中一種：
  - `@tanstack/react-router` 的 `defaultRenderHandler`
    - 這將在伺服器入口中渲染您的應用程式，並自動處理應用程式層級的注水/脫水，同時自動實作 RouterServer 元件。
      或：
  - `@tanstack/react-router` 的 `renderRouterToString`
    - 這與 defaultRenderHandler 的不同之處在於，它允許您手動指定 `Router` 上的 `Wrap` 元件選項，以及您可能需要用來包裝它的任何其他提供者。
  - `@tanstack/react-router` 的 `RouterServer`
    - 這實作了 `Router` 上的 `Wrap` 元件選項

### 自動伺服器歷史記錄

在客戶端，Router 預設使用 `createBrowserHistory` 的實例，這是客戶端上首選的歷史記錄類型。但是在伺服器上，您會想要使用 `createMemoryHistory` 的實例。這是因為 `createBrowserHistory` 使用 `window` 物件，而該物件在伺服器上不存在。這在 RouterServer 元件中會自動為您處理。

### 自動載入器脫水/注水

路由獲取的已解析載入器資料會由 TanStack Router 自動脫水和注水，只要您完成本指南中概述的標準 SSR 步驟即可。

⚠️ 如果您使用延遲資料串流，您還需要確保已實作本指南末尾附近的 [SSR 串流與串流轉換](#streaming-ssr) 模式。

有關如何利用資料載入的更多資訊，請參閱[資料載入](../data-loading.md)指南。

### 建立路由器

由於您的路由器將同時存在於伺服器和客戶端，因此重要的是以在這兩個環境之間保持一致的方式建立路由器。最簡單的方法是在共享檔案中公開一個 `createRouter` 函式，該函式可以被伺服器和客戶端入口檔案匯入和呼叫。

```tsx
// src/router.tsx
import { createRouter as createTanstackRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

export function createRouter() {
  return createTanstackRouter({ routeTree })
}

declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof createRouter>
  }
}
```

### 在伺服器上渲染應用程式

現在您有了一個路由器實例，它已為目前 URL 載入了所有關鍵資料，您可以在伺服器上渲染您的應用程式：

使用 `defaultRenderHandler`

```tsx
// src/entry-server.tsx
import {
  createRequestHandler,
  defaultRenderToString,
} from '@tanstack/react-router/ssr/server'
import { createRouter } from './router'

export async function render({ request }: { request: Request }) {
  const handler = createRequestHandler({ request, createRouter })

  return await handler(defaultRenderHandler)
}
```

使用 `renderRouterToString`

```tsx
// src/entry-server.tsx
import {
  createRequestHandler,
  renderRouterToString,
  RouterServer,
} from '@tanstack/react-router/ssr/server'
import { createRouter } from './router'

export function render({ request }: { request: Request }) {
  const handler = createRequestHandler({ request, createRouter })

  return handler(({ request, responseHeaders, router }) =>
    renderRouterToString({
      request,
      responseHeaders,
      router,
      children: <RouterServer router={router} />,
    }),
  )
}
```

注意：createRequestHandler 方法需要一個符合 Web API 標準的 Request 物件，而 handler 方法將返回一個符合 Web API 標準的 Response 承諾。

如果您使用的伺服器框架（如 Express）使用自己的 Request 和 Response 物件，您需要在兩者之間進行轉換。請查看範例以了解此類實作的可能樣貌。

## 在客戶端渲染應用程式

在客戶端，事情要簡單得多。

- 建立您的路由器實例
- 使用 `<RouterClient />` 元件渲染您的應用程式

[//]: # 'ClientEntryFileExample'

```tsx
// src/entry-client.tsx
import { hydrateRoot } from 'react-dom/client'
import { RouterClient } from '@tanstack/react-router/ssr/client'
import { createRouter } from './router'

const router = createRouter()

hydrateRoot(document, <RouterClient router={router} />)
```

[//]: # 'ClientEntryFileExample'

有了這個設定，您的應用程式將在伺服器上渲染，然後在客戶端上注水！

## 串流 SSR

串流 SSR 是最現代的 SSR 模式，是持續且漸進式地將 HTML 標記傳送到客戶端的過程，同時在伺服器上進行渲染。這在概念上與傳統的 SSR 略有不同，因為除了能夠脫水和注水關鍵的首次繪製、標記和資料之外，優先級較低或回應時間較慢的標記和資料可以在初始渲染之後但在同一個請求中串流傳送到客戶端。

此模式對於具有緩慢或高延遲資料獲取需求的頁面很有用。例如，如果您有一個需要從第三方 API 獲取資料的頁面，您可以將關鍵的初始標記和資料串流傳送到客戶端，然後在解析第三方資料時將較不重要的資料串流傳送到客戶端。

> [!NOTE]
> 只要您使用 `defaultStreamHandler` 或 `renderRouterToStream`，此串流模式就會自動執行。

使用 `defaultStreamHandler`

```tsx
// src/entry-server.tsx
import {
  createRequestHandler,
  defaultStreamHandler,
} from '@tanstack/react-router/ssr/server'
import { createRouter } from './router'

export async function render({ request }: { request: Request }) {
  const handler = createRequestHandler({ request, createRouter })

  return await handler(defaultStreamHandler)
}
```

使用 `renderRouterToStream`

```tsx
// src/entry-server.tsx
import {
  createRequestHandler,
  renderRouterToStream,
  RouterServer,
} from '@tanstack/react-router/ssr/server'
import { createRouter } from './router'

export function render({ request }: { request: Request }) {
  const handler = createRequestHandler({ request, createRouter })

  return handler(({ request, responseHeaders, router }) =>
    renderRouterToStream({
      request,
      responseHeaders,
      router,
      children: <RouterServer router={router} />,
    }),
  )
}
```

## 串流脫水/注水

串流脫水/注水是一種進階模式，它超越了標記，允許您從伺服器脫水並串流傳送任何支援資料到客戶端，並在到達時進行注水。這對於可能需要進一步使用/管理在伺服器上用於渲染初始標記的底層資料的應用程式很有用。

## 資料序列化

使用 SSR 時，在伺服器和客戶端之間傳遞的資料必須在跨網路邊界傳送之前進行序列化。TanStack Router 使用非常輕量級的序列化器來處理此序列化，該序列化器支援超出 JSON.stringify/JSON.parse 的常見資料類型。

開箱即用，支援以下類型：

- `undefined`
- `Date`
- `Error`
- `FormData`

如果您認為預設應該支援其他類型，請在 TanStack Router 儲存庫上開啟問題。

如果您使用更複雜的資料類型，如 `Map`、`Set`、`BigInt` 等，您可能需要使用自訂序列化器來確保您的類型定義準確且您的資料被正確序列化和反序列化。我們目前正在開發更強大的序列化器和自訂應用程式序列化器的方法。如果您有興趣幫忙，請開啟問題！
