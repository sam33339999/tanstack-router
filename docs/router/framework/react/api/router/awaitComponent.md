---
id: awaitComponent
title: Await 元件
---

`Await` 元件是一個會暫停直到提供的 Promise 被解析或拒絕的元件。
這僅對於 React 18 是必要的。
如果你使用的是 React 19，可以改用 `use()` Hook。

## Await 屬性

`Await` 元件接受以下屬性：

### `props.promise` 屬性

- 型別：`Promise<T>`
- 必要的
- 要等待的 Promise。

### `props.children` 屬性

- 型別：`(result: T) => React.ReactNode`
- 必要的
- 一個將使用 Promise 解析值來呼叫的函式。

## Await 回傳值

- 如果 Promise 被拒絕，則拋出錯誤。
- 如果 Promise 處於待處理狀態，則暫停（拋出 Promise）。
- 如果 Promise 已解析，則使用 `props.children` 作為渲染函式返回延遲 Promise 的解析值。

## 範例

```tsx
import { Await } from '@tanstack/react-router'

function Component() {
  const { deferredPromise } = route.useLoaderData()

  return (
    <Await promise={deferredPromise}>
      {(data) => <div>{JSON.stringify(data)}</div>}
    </Await>
  )
}
```
