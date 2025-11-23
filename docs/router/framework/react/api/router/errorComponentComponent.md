---
id: errorComponentComponent
title: ErrorComponent 元件
---

`ErrorComponent` 元件是一個渲染錯誤訊息並可選擇性地顯示錯誤訊息的元件。

## ErrorComponent 屬性

`ErrorComponent` 元件接受以下屬性：

### `props.error` 屬性

- 型別：`TError`（預設為 `Error`）
- 元件子元素拋出的錯誤

### `props.info` 屬性

- 型別：`{ componentStack: string }`
- 可選的
- 有關錯誤拋出位置的額外資訊，例如 React 元件堆疊追蹤。

### `props.reset` 屬性

- 型別：`() => void`
- 用於以程式設計方式重置錯誤狀態的函式

## ErrorComponent 回傳值

- 返回一個格式化的錯誤訊息，如果存在則包含錯誤的訊息。
- 可以透過點擊「Show Error」按鈕來切換錯誤訊息。
- 預設情況下，在開發環境中會顯示錯誤訊息。
