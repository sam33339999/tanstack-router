---
id: external-data-loading
title: 外部資料載入
---

> [!IMPORTANT]
> 本指南專注於外部狀態管理函式庫及其與 TanStack Router 的整合，涵蓋資料獲取、SSR、水合/脫水以及串流。如果你還沒有閱讀標準的[資料載入](../data-loading.md)指南，請先閱讀。

## 是要**儲存**還是**協調**？

雖然 Router 本身就能夠儲存和管理大多數資料需求，但有時候你可能會想要更強大的解決方案！

Router 被設計為外部資料獲取和快取函式庫的完美**協調者**。這意味著你可以使用任何你想要的資料獲取/快取函式庫，而 Router 將以符合使用者導航和新鮮度期望的方式協調你的資料載入。

## 支援哪些資料獲取函式庫？

任何支援非同步 Promise 的資料獲取函式庫都可以與 TanStack Router 一起使用。包括：

- [TanStack Query](https://tanstack.com/query/latest/docs/react/overview)
- [SWR](https://swr.vercel.app/)
- [RTK Query](https://redux-toolkit.js.org/rtk-query/overview)
- [urql](https://formidable.com/open-source/urql/)
- [Relay](https://relay.dev/)
- [Apollo](https://www.apollographql.com/docs/react/)

或者，甚至...

- [Zustand](https://zustand-demo.pmnd.rs/)
- [Jotai](https://jotai.org/)
- [Recoil](https://recoiljs.org/)
- [Redux](https://redux.js.org/)

實際上，任何**能夠回傳 Promise 並讀取/寫入資料**的函式庫都可以整合。

## 使用 Loader 確保資料已載入

將外部快取/資料函式庫整合到 Router 的最簡單方法是使用 `route.loader`，以確保路由內所需的資料已載入並準備好顯示。

> ⚠️ 但為什麼？在 loader 中預載關鍵渲染資料非常重要，原因如下：
>
> - 沒有「載入閃爍」狀態
> - 沒有由元件式獲取引起的瀑布式資料獲取
> - 對 SEO 更好。如果你的資料在渲染時可用，它將被搜尋引擎索引。

這是一個簡單的示例（不要這樣做），展示如何使用路由的 `loader` 選項來為某些資料預填快取：

```tsx
// src/routes/posts.tsx
let postsCache = []

export const Route = createFileRoute('/posts')({
  loader: async () => {
    postsCache = await fetchPosts()
  },
  component: () => {
    return (
      <div>
        {postsCache.map((post) => (
          <Post key={post.id} post={post} />
        ))}
      </div>
    )
  },
})
```

這個範例**顯然有缺陷**，但說明了你可以使用路由的 `loader` 選項來為快取預填資料。讓我們看一個使用 TanStack Query 的更實際範例。

- 將 `fetchPosts` 替換為你偏好的資料獲取函式庫的預取 API
- 將 `postsCache` 替換為你偏好的資料獲取函式庫的讀取或獲取 API 或 hook

## 使用 TanStack Query 的更實際範例

讓我們看一個使用 TanStack Query 的更實際範例。

```tsx
// src/routes/posts.tsx
const postsQueryOptions = queryOptions({
  queryKey: ['posts'],
  queryFn: () => fetchPosts(),
})

export const Route = createFileRoute('/posts')({
  // 使用 `loader` 選項確保資料已載入
  loader: () => queryClient.ensureQueryData(postsQueryOptions),
  component: () => {
    // 從快取讀取資料並訂閱更新
    const {
      data: { posts },
    } = useSuspenseQuery(postsQueryOptions)

    return (
      <div>
        {posts.map((post) => (
          <Post key={post.id} post={post} />
        ))}
      </div>
    )
  },
})
```

### 使用 TanStack Query 處理錯誤

當使用 `TanStack Query` 的 `suspense` 時發生錯誤，你需要讓查詢知道在重新渲染時你想要再試一次。這可以透過使用 `useQueryErrorResetBoundary` hook 提供的 `reset` 函式來完成。你可以在錯誤元件掛載時立即在 effect 中呼叫此函式。這將確保查詢被重設，並在路由元件再次渲染時嘗試重新獲取資料。這也將涵蓋使用者離開路由而不是點擊 `retry` 按鈕的情況。

```tsx
export const Route = createFileRoute('/')({
  loader: () => queryClient.ensureQueryData(postsQueryOptions),
  errorComponent: ({ error, reset }) => {
    const router = useRouter()
    const queryErrorResetBoundary = useQueryErrorResetBoundary()

    useEffect(() => {
      // 重設查詢錯誤邊界
      queryErrorResetBoundary.reset()
    }, [queryErrorResetBoundary])

    return (
      <div>
        {error.message}
        <button
          onClick={() => {
            // 使路由失效以重新載入 loader，並重設任何路由錯誤邊界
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

## SSR 脫水/水合

有能力的工具可以與 TanStack Router 便利的脫水/水合 API 整合，在伺服器和客戶端之間傳輸脫水資料，並在需要時重新水合。讓我們看看如何處理第三方關鍵資料和第三方延遲資料。

## 關鍵資料的脫水/水合

**對於首次渲染/繪製所需的關鍵資料**，TanStack Router 在配置 `Router` 時支援 **`dehydrate` 和 `hydrate`** 選項。這些回呼是在路由正常進行脫水和水合時自動在伺服器和客戶端呼叫的函式，並允許你用自己的資料增強脫水資料。

`dehydrate` 函式可以回傳任何可序列化的 JSON 資料，這些資料將被合併並注入到發送給客戶端的脫水負載中。

例如，讓我們對 TanStack Query 的 `QueryClient` 進行脫水和水合，以便我們在伺服器上獲取的資料可以在客戶端上進行水合。

```tsx
// src/router.tsx

export function createRouter() {
  // 確保在你的 `createRouter` 函式內部建立 loader 客戶端或類似的資料
  // 儲存。這確保你的資料儲存對每個請求都是唯一的，
  // 並且始終存在於伺服器和客戶端。
  const queryClient = new QueryClient()

  return createRouter({
    routeTree,
    // 可選地將你的 loaderClient 提供給路由上下文以方便使用
    //（你可以將任何你想要的東西提供給路由上下文！）
    context: {
      queryClient,
    },
    // 在伺服器上，對 loader 客戶端進行脫水，以便路由
    // 可以將其序列化並發送給客戶端
    dehydrate: () => {
      return {
        queryClientState: dehydrate(queryClient),
      }
    },
    // 在客戶端上，使用我們在伺服器上脫水的資料
    // 對 loader 客戶端進行水合
    hydrate: (dehydrated) => {
      hydrate(queryClient, dehydrated.queryClientState)
    },
    // 可選地，我們可以使用 `Wrap` 將我們的路由包裝在 loader 客戶端提供者中
    Wrap: ({ children }) => {
      return (
        <QueryClientProvider client={queryClient}>
          {children}
        </QueryClientProvider>
      )
    },
  })
}
```
