---
id: createFileRouteFunction
title: createFileRoute 函式
---

`createFileRoute` 函式是一個工廠，可用於建立基於檔案的路由實例。此路由實例隨後可以透過 `tsr generate` 和 `tsr watch` 指令自動生成路由樹。

## createFileRoute 選項

`createFileRoute` 函式接受單一參數，型別為 `string`，表示要生成路由的檔案的 `path`。

### `path` 選項

- 型別：`string` 字面量
- 必要的，但**會由 `tsr generate` 和 `tsr watch` 指令自動插入和更新**
- 要生成路由的檔案的完整路徑

## createFileRoute 回傳值

一個新函式，接受單一參數，型別為 [`RouteOptions`](../RouteOptionsType.md)，將用於配置檔案 [`Route`](../RouteType.md) 實例。

> ⚠️ 注意：為了讓 `tsr generate` 和 `tsr watch` 正常運作，檔案路由實例必須使用 `Route` 識別符從檔案中匯出。

## 範例

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/')({
  loader: () => {
    return 'Hello World'
  },
  component: IndexComponent,
})

function IndexComponent() {
  const data = Route.useLoaderData()
  return <div>{data}</div>
}
```
