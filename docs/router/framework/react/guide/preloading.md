---
title: 預載入
---

TanStack Router 中的預載入是一種在使用者實際導航到路由之前就先載入路由的方式。這對於使用者接下來可能會訪問的路由非常有用。例如，如果你有一個文章列表，且使用者很可能會點擊其中一篇，你可以預載入該文章路由，這樣當使用者點擊時就能立即顯示。

## 支援的預載入策略

- 意圖觸發
  - 透過**「意圖」**進行預載入，會使用 `<Link>` 元件上的滑鼠懸停和觸控開始事件來預載入目標路由的相依資源。
  - 這個策略適用於預載入使用者接下來可能訪問的路由。
- 可視區域可見性
  - 透過**「可視區域」**進行預載入，會使用 Intersection Observer API 來在 `<Link>` 元件進入可視區域時預載入目標路由的相依資源。
  - 這個策略適用於預載入位於螢幕下方或螢幕外的路由。
- 渲染
  - 透過**「渲染」**進行預載入，會在 `<Link>` 元件渲染到 DOM 時立即預載入目標路由的相依資源。
  - 這個策略適用於預載入總是需要的路由。

## 預載入的資料會在記憶體中保留多久？

預載入的路由匹配會暫時快取在記憶體中，但有幾個重要的注意事項：

- **未使用的預載入資料預設會在 30 秒後被移除。** 這可以透過在路由器上設定 `defaultPreloadMaxAge` 選項來配置。
- **顯然，當路由被載入時，其預載入版本會被提升為路由器的正常待處理匹配狀態。**

如果你需要更多控制預載入、快取和/或預載入資料的垃圾回收，你應該使用外部快取函式庫，例如 [TanStack Query](https://tanstack.com/query)。

為你的應用程式預載入路由最簡單的方式，是為整個路由器設定 `defaultPreload` 選項為 `intent`：

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  // ...
  defaultPreload: 'intent',
})
```

這會為你應用程式中的所有 `<Link>` 元件預設開啟 `intent` 預載入。你也可以在個別的 `<Link>` 元件上設定 `preload` 屬性來覆蓋預設行為。

## 預載入延遲

預設情況下，預載入會在使用者懸停或觸碰 `<Link>` 元件 **50 毫秒**後開始。你可以透過在路由器上設定 `defaultPreloadDelay` 選項來更改此延遲：

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  // ...
  defaultPreloadDelay: 100,
})
```

你也可以在個別的 `<Link>` 元件上設定 `preloadDelay` 屬性，以逐個連結的方式覆蓋預設行為。

## 內建預載入與 `preloadStaleTime`

如果你使用內建的載入器，你可以透過設定 `routerOptions.defaultPreloadStaleTime` 或 `routeOptions.preloadStaleTime` 為毫秒數，來控制預載入資料被視為新鮮資料的時長，直到觸發另一次預載入。**預設情況下，預載入資料會被視為新鮮資料 30 秒。**

要更改此設定，你可以在路由器上設定 `defaultPreloadStaleTime` 選項：

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  // ...
  defaultPreloadStaleTime: 10_000,
})
```

或者，你可以在個別路由上使用 `routeOptions.preloadStaleTime` 選項：

```tsx
// src/routes/posts.$postId.tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params }) => fetchPost(params.postId),
  // 如果預載入快取超過 10 秒，則重新預載入路由
  preloadStaleTime: 10_000,
})
```

## 與外部函式庫一起預載入

當整合像 React Query 這樣的外部快取函式庫時，這些函式庫有自己的機制來判斷資料是否過時，你可能會想覆蓋 TanStack Router 預設的預載入和 stale-while-revalidate 邏輯。這些函式庫通常使用像 staleTime 這樣的選項來控制資料的新鮮度。

要在 TanStack Router 中自訂預載入行為並充分利用你的外部函式庫的快取策略，你可以透過將 `routerOptions.defaultPreloadStaleTime` 或 `routeOptions.preloadStaleTime` 設定為 0 來繞過內建快取。這確保所有預載入在內部都被標記為過時，並且載入器總是會被調用，允許你的外部函式庫（例如 React Query）來管理資料載入和快取。

例如：

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  // ...
  defaultPreloadStaleTime: 0,
})
```

這樣一來，你就可以使用像 React Query 的 `staleTime` 這樣的選項來控制預載入的新鮮度。

## 手動預載入

如果你需要手動預載入路由，可以使用路由器的 `preloadRoute` 方法。它接受一個標準的 TanStack `NavigateOptions` 物件，並返回一個在路由預載入完成時解析的 promise。

```tsx
function Component() {
  const router = useRouter()

  useEffect(() => {
    async function preload() {
      try {
        const matches = await router.preloadRoute({
          to: postRoute,
          params: { id: 1 },
        })
      } catch (err) {
        // 預載入路由失敗
      }
    }

    preload()
  }, [router])

  return <div />
}
```

如果你只需要預載入路由的 JS 程式碼區塊，可以使用路由器的 `loadRouteChunk` 方法。它接受一個路由物件，並返回一個在路由區塊載入完成時解析的 promise。

```tsx
function Component() {
  const router = useRouter()

  useEffect(() => {
    async function preloadRouteChunks() {
      try {
        const postsRoute = router.routesByPath['/posts']
        await Promise.all([
          router.loadRouteChunk(router.routesByPath['/']),
          router.loadRouteChunk(postsRoute),
          router.loadRouteChunk(postsRoute.parentRoute),
        ])
      } catch (err) {
        // 預載入路由區塊失敗
      }
    }

    preloadRouteChunks()
  }, [router])

  return <div />
}
```
