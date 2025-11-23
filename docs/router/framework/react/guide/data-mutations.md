---
title: 資料變更
---

由於 TanStack Router 不會儲存或快取資料，它在資料變更中的角色微乎其微，除了回應來自外部變更事件可能產生的 URL 副作用之外。話雖如此，我們整理了一系列您可能會覺得有用的變更相關功能，以及實作這些功能的函式庫。

尋找並使用支援以下功能的變更工具：

- 處理和快取提交狀態
- 提供本地端和全域的樂觀 UI 支援
- 內建的 hook 來連接失效機制（或自動支援它）
- 同時處理多個進行中的變更操作
- 將變更狀態組織為全域可存取的資源
- 提交狀態歷史記錄和垃圾回收

一些建議的函式庫：

- [TanStack Query](https://tanstack.com/query/latest/docs/react/guides/mutations)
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

與資料獲取類似，變更狀態並非一體適用的解決方案，因此您需要選擇適合您和團隊需求的解決方案。我們建議嘗試幾種不同的解決方案，看看哪種最適合您。

> ⚠️ 還在這裡嗎？提交狀態在持久化方面是一個有趣的話題。您要永遠保留每個變更操作嗎？如何知道何時該清除它？如果使用者離開畫面後又返回怎麼辦？讓我們深入探討！

## 在變更操作後使 TanStack Router 失效

TanStack Router 內建了短期快取功能。因此，即使我們在路由匹配卸載後不會儲存任何資料，但如果對儲存在 Router 中的資料進行任何相關變更，目前路由匹配的資料很有可能會變得過時。

當對 loader 資料進行相關變更時，我們可以使用 `router.invalidate` 強制路由器重新載入所有目前的路由匹配：

```tsx
const router = useRouter()

const addTodo = async (todo: Todo) => {
  try {
    await api.addTodo()
    router.invalidate()
  } catch {
    //
  }
}
```

使所有目前的路由匹配失效會在背景執行，因此現有資料將繼續被使用，直到新資料準備就緒，就像您導航到新路由一樣。

如果您想等待失效操作直到所有 loader 完成，請將 `{sync: true}` 傳入 `router.invalidate`：

```tsx
const router = useRouter()

const addTodo = async (todo: Todo) => {
  try {
    await api.addTodo()
    await router.invalidate({ sync: true })
  } catch {
    //
  }
}
```

## 長期變更狀態

無論使用哪種變更函式庫，變更操作通常會產生與其提交相關的狀態。雖然大多數變更操作是一次性的，但某些變更狀態的生命週期較長，可能是為了支援樂觀 UI 或向使用者提供有關提交狀態的回饋。大多數狀態管理器會正確地保留這些提交狀態，並公開它們以便顯示載入動畫、成功訊息、錯誤訊息等 UI 元素。

讓我們考慮以下互動情境：

- 使用者導航到 `/posts/123/edit` 畫面來編輯文章
- 使用者編輯 `123` 文章，成功後在編輯器下方看到文章已更新的成功訊息
- 使用者導航到 `/posts` 畫面
- 使用者再次返回到 `/posts/123/edit` 畫面

在不通知您的變更管理函式庫有關路由變更的情況下，您的提交狀態可能仍然存在，當使用者返回先前的畫面時，仍會看到**「文章已成功更新」**的訊息。這並不理想。顯然，我們的意圖並不是要永遠保留這個變更狀態，對吧？！

## 使用變更鍵值

希望且理論上，最簡單的方法是讓您的變更函式庫支援鍵值機制，使您的變更狀態在鍵值改變時重置：

```tsx
const routeApi = getRouteApi('/room/$roomId/chat')

function ChatRoom() {
  const { roomId } = routeApi.useParams()

  const sendMessageMutation = useCoolMutation({
    fn: sendMessage,
    // 當 roomId 改變時清除變更狀態
    // 包括任何提交狀態
    key: ['sendMessage', roomId],
  })

  // 發送一堆訊息
  const test = () => {
    sendMessageMutation.mutate({ roomId, message: 'Hello!' })
    sendMessageMutation.mutate({ roomId, message: 'How are you?' })
    sendMessageMutation.mutate({ roomId, message: 'Goodbye!' })
  }

  return (
    <>
      {sendMessageMutation.submissions.map((submission) => {
        return (
          <div>
            <div>{submission.status}</div>
            <div>{submission.message}</div>
          </div>
        )
      })}
    </>
  )
}
```

## 使用 `router.subscribe` 方法

對於沒有鍵值機制的函式庫，我們可能需要在使用者離開畫面時手動重置變更狀態。為了解決這個問題，我們可以使用 TanStack Router 的 `invalidate` 和 `subscribe` 方法，在使用者不再需要變更狀態時將其清除。

`router.subscribe` 方法是一個函式，用於訂閱各種路由器事件的回呼。我們在這裡將使用的特定事件是 `onResolved` 事件。重要的是要理解，此事件會在位置路徑_發生變更（不只是重新載入）並最終解析_時觸發。

這是重置舊變更狀態的好地方。以下是一個範例：

```tsx
const router = createRouter()
const coolMutationCache = createCoolMutationCache()

const unsubscribeFn = router.subscribe('onResolved', () => {
  // 當路由變更時重置變更狀態
  coolMutationCache.clear()
})
```
