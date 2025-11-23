---
id: catchBoundaryComponent
title: CatchBoundary 元件
---

`CatchBoundary` 元件是一個捕獲其子元件拋出的錯誤、渲染錯誤元件並可選擇性地呼叫 `onCatch` 回呼的元件。它還接受一個 `getResetKey` 函式，可用於在鍵變更時以宣告方式重置元件的狀態。

## CatchBoundary 屬性

`CatchBoundary` 元件接受以下屬性：

### `props.getResetKey` 屬性

- 型別：`() => string`
- 必要的
- 一個返回字串的函式，當鍵變更時將用於重置元件的狀態。

### `props.children` 屬性

- 型別：`React.ReactNode`
- 必要的
- 當沒有錯誤時要渲染的元件子元素

### `props.errorComponent` 屬性

- 型別：`React.ReactNode`
- 可選的 - [`預設：ErrorComponent`](../errorComponentComponent.md)
- 當發生錯誤時要渲染的元件。

### `props.onCatch` 屬性

- 型別：`(error: any) => void`
- 可選的
- 一個回呼，將使用元件子元素拋出的錯誤來呼叫。

## CatchBoundary 回傳值

- 如果沒有錯誤，則返回元件的子元素。
- 如果有錯誤，則返回 `errorComponent`。

## 範例

```tsx
import { CatchBoundary } from '@tanstack/react-router'

function Component() {
  return (
    <CatchBoundary
      getResetKey={() => 'reset'}
      onCatch={(error) => console.error(error)}
    >
      <div>My Component</div>
    </CatchBoundary>
  )
}
```
