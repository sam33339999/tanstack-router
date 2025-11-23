---
id: deferFunction
title: defer 函式
---

> [!CAUTION]
> 你不再需要手動呼叫 `defer`，Promise 現在會自動處理。

`defer` 函式將 Promise 包裝為具有延遲狀態物件，可用於檢查 Promise 的狀態。此延遲 Promise 隨後可以傳遞給 [`useAwaited`](../useAwaitedHook.md) Hook 或 [`<Await>`](../awaitComponent.md) 元件，以暫停直到 Promise 被解析或拒絕。

`defer` 函式接受單一參數，即要使用延遲狀態物件包裝的 `promise`。

## defer 選項

- 型別：`Promise<T>`
- 必要的
- 要使用延遲狀態物件包裝的 Promise。

## defer 回傳值

- 一個可以傳遞給 [`useAwaited`](../useAwaitedHook.md) Hook 或 [`<Await>`](../awaitComponent.md) 元件的 Promise。

## 範例

```tsx
import { defer } from '@tanstack/react-router'

const route = createRoute({
  loader: () => {
    const deferredPromise = defer(fetch('/api/data'))
    return { deferredPromise }
  },
  component: MyComponent,
})

function MyComponent() {
  const { deferredPromise } = Route.useLoaderData()

  const data = useAwaited({ promise: deferredPromise })

  // 或

  return (
    <Await promise={deferredPromise}>
      {(data) => <div>{JSON.stringify(data)}</div>}
    </Await>
  )
}
```
