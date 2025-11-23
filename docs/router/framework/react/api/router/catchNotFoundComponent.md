---
id: catchNotFoundComponent
title: CatchNotFound 元件
---

`CatchNotFound` 元件是一個捕獲其子元件拋出的找不到錯誤、渲染後備元件並可選擇性地呼叫 `onCatch` 回呼的元件。當路徑名稱變更時，它會重置。

## CatchNotFound 屬性

`CatchNotFound` 元件接受以下屬性：

### `props.children` 屬性

- 型別：`React.ReactNode`
- 必要的
- 當沒有錯誤時要渲染的元件子元素

### `props.fallback` 屬性

- 型別：`(error: NotFoundError) => React.ReactElement`
- 可選的
- 當發生錯誤時要渲染的元件

### `props.onCatch` 屬性

- 型別：`(error: any) => void`
- 可選的
- 一個回呼，將使用元件子元素拋出的錯誤來呼叫

## CatchNotFound 回傳值

- 如果沒有錯誤，則返回元件的子元素。
- 如果有錯誤，則返回 `fallback`。

## 範例

```tsx
import { CatchNotFound } from '@tanstack/react-router'

function Component() {
  return (
    <CatchNotFound
      fallback={(error) => <p>Not found error! {JSON.stringify(error)}</p>}
    >
      <ComponentThatMightThrowANotFoundError />
    </CatchNotFound>
  )
}
```
