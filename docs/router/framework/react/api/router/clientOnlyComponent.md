---
id: clientOnlyComponent
title: ClientOnly 元件
---

`ClientOnly` 元件用於僅在客戶端渲染元件，而不會因水合錯誤而破壞伺服器端渲染。它接受一個 `fallback` 屬性，如果 JS 尚未在客戶端載入，則會渲染該屬性。

## 屬性

`ClientOnly` 元件接受以下屬性：

### `props.fallback` 屬性

如果 JS 尚未在客戶端載入，則要渲染的後備元件。

### `props.children` 屬性

如果 JS 已在客戶端載入，則要渲染的元件。

## 回傳值

- 如果 JS 已在客戶端載入，則返回元件的子元素。
- 如果 JS 尚未在客戶端載入，則返回 `fallback` 元件。

## 範例

```tsx
// src/routes/dashboard.tsx
import { ClientOnly, createFileRoute } from '@tanstack/react-router'
import {
  Charts,
  FallbackCharts,
} from './charts-that-break-server-side-rendering'

export const Route = createFileRoute('/dashboard')({
  component: Dashboard,
  // ... 其他路由選項
})

function Dashboard() {
  return (
    <div>
      <p>Dashboard</p>
      <ClientOnly fallback={<FallbackCharts />}>
        <Charts />
      </ClientOnly>
    </div>
  )
}
```
