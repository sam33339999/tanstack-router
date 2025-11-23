---
id: deferred-data-loading
title: 延遲資料載入
---

TanStack Router 的設計是並行執行載入器（loaders），並在渲染下一個路由之前等待所有載入器完成。這在大多數情況下都很好，但偶爾你可能希望更早地向使用者顯示一些內容，同時讓其餘資料在背景中載入。

延遲資料載入是一種模式，允許路由器渲染下一個位置的關鍵資料/標記，同時較慢的非關鍵路由資料在背景中解析。此過程在客戶端和伺服器（透過串流）上都有效，是提升應用程式感知效能的絕佳方式。

如果你正在使用像 [TanStack Query](https://tanstack.com/query/latest) 或任何其他資料擷取函式庫，那麼延遲資料載入的運作方式會有所不同。請跳到[使用外部函式庫的延遲資料載入](#deferred-data-loading-with-external-libraries)章節了解更多資訊。

## 使用 `Await` 進行延遲資料載入

要延遲載入較慢或非關鍵的資料，請在載入器回應中回傳一個**未等待/未解析**的 promise：

```tsx
// src/routes/posts.$postId.tsx
import { createFileRoute, defer } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$postId')({
  loader: async () => {
    // 擷取一些較慢的資料，但不要等待它
    const slowDataPromise = fetchSlowData()

    // 擷取並等待一些快速解析的資料
    const fastData = await fetchFastData()

    return {
      fastData,
      deferredSlowData: slowDataPromise,
    }
  },
})
```

一旦任何已等待的 promise 被解析，下一個路由將開始渲染，而延遲的 promise 會繼續解析。

在元件中，延遲的 promise 可以使用 `Await` 元件來解析和使用：

```tsx
// src/routes/posts.$postId.tsx
import { createFileRoute, Await } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$postId')({
  // ...
  component: PostIdComponent,
})

function PostIdComponent() {
  const { deferredSlowData, fastData } = Route.useLoaderData()

  // 用 fastData 做一些事情

  return (
    <Await promise={deferredSlowData} fallback={<div>載入中...</div>}>
      {(data) => {
        return <div>{data}</div>
      }}
    </Await>
  )
}
```

> [!TIP]
> 如果你的元件使用了程式碼分割（code-split），你可以使用 [getRouteApi 函式](../code-splitting.md#manually-accessing-route-apis-in-other-files-with-the-getrouteapi-helper)來避免必須匯入 `Route` 設定才能存取型別化的 `useLoaderData()` hook。

`Await` 元件透過觸發最近的 suspense 邊界來解析 promise，直到它被解析為止，之後它會將元件的 `children` 作為函式與解析的資料一起渲染。

如果 promise 被拒絕，`Await` 元件將拋出序列化的錯誤，該錯誤可以被最近的錯誤邊界捕獲。

[//]: # 'DeferredWithAwaitFinalTip'

> [!TIP]
> 在 React 19 中，你可以使用 `use()` hook 來替代 `Await`

[//]: # 'DeferredWithAwaitFinalTip'

## 使用外部函式庫的延遲資料載入

當你擷取路由資訊的策略依賴於使用外部函式庫（如 [TanStack Query](https://tanstack.com/query)）的[外部資料載入](../external-data-loading.md)時，延遲資料載入的運作方式會有所不同，因為該函式庫會在 TanStack Router 之外為你處理資料擷取和快取。

因此，你將不使用 `defer` 和 `Await`，而是使用路由的 `loader` 來啟動資料擷取，然後使用該函式庫的 hooks 在元件中存取資料。

```tsx
// src/routes/posts.$postId.tsx
import { createFileRoute } from '@tanstack/react-router'
import { slowDataOptions, fastDataOptions } from '~/api/query-options'

export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ context: { queryClient } }) => {
    // 啟動一些較慢資料的擷取，但不要等待它
    queryClient.prefetchQuery(slowDataOptions())

    // 擷取並等待一些快速解析的資料
    await queryClient.ensureQueryData(fastDataOptions())
  },
})
```

然後在你的元件中，你可以使用該函式庫的 hooks 來存取資料：

```tsx
// src/routes/posts.$postId.tsx
import { createFileRoute } from '@tanstack/react-router'
import { useSuspenseQuery } from '@tanstack/react-query'
import { slowDataOptions, fastDataOptions } from '~/api/query-options'

export const Route = createFileRoute('/posts/$postId')({
  // ...
  component: PostIdComponent,
})

function PostIdComponent() {
  const fastData = useSuspenseQuery(fastDataOptions())

  // 用 fastData 做一些事情

  return (
    <Suspense fallback={<div>載入中...</div>}>
      <SlowDataComponent />
    </Suspense>
  )
}

function SlowDataComponent() {
  const data = useSuspenseQuery(slowDataOptions())

  return <div>{data}</div>
}
```

## 快取與失效

串流的 promise 遵循與它們關聯的載入器資料相同的生命週期。它們甚至可以被預載！

[//]: # 'SSRContent'

## SSR 與串流延遲資料

**串流需要支援它的伺服器，以及 TanStack Router 被正確配置來使用它。**

請閱讀完整的[串流 SSR 指南](../ssr.md#streaming-ssr)，以獲得有關如何設定伺服器進行串流的逐步說明。

## SSR 串流生命週期

以下是 TanStack Router 延遲資料串流運作方式的高階概述：

- 伺服器
  - Promise 在從路由載入器回傳時被標記和追蹤
  - 所有載入器解析，任何延遲的 promise 都會被序列化並嵌入到 html 中
  - 路由開始渲染
  - 使用 `<Await>` 元件渲染的延遲 promise 觸發 suspense 邊界，允許伺服器串流 html 到該點
- 客戶端
  - 客戶端從伺服器接收初始 html
  - `<Await>` 元件使用佔位符 promise 暫停，同時等待它們的資料在伺服器上解析
- 伺服器
  - 當延遲的 promise 解析時，它們的結果（或錯誤）會被序列化並透過內嵌腳本標籤串流到客戶端
  - 已解析的 `<Await>` 元件及其 suspense 邊界被解析，它們產生的 HTML 會連同它們的脫水資料一起串流到客戶端
- 客戶端
  - `<Await>` 中暫停的佔位符 promise 會使用串流的資料/錯誤回應來解析，並渲染結果或將錯誤拋出到最近的錯誤邊界

[//]: # 'SSRContent'
