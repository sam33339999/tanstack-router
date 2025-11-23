---
id: createLazyFileRouteFunction
title: createLazyFileRoute 函式
---

`createLazyFileRoute` 函式用於建立部分基於檔案的路由實例，當匹配時會延遲載入。此路由實例只能用於配置路由的[非關鍵屬性](../../../guide/code-splitting.md#how-does-tanstack-router-split-code)，例如 `component`、`pendingComponent`、`errorComponent` 和 `notFoundComponent`。

## createLazyFileRoute 選項

`createLazyFileRoute` 函式接受單一參數，型別為 `string`，表示要生成路由的檔案的 `path`。

### `path`

- 型別：`string`
- 必要的，但**會由 `tsr generate` 和 `tsr watch` 指令自動插入和更新**
- 要生成路由的檔案的完整路徑。

### createLazyFileRoute 回傳值

一個新函式，接受單一參數，為 [`RouteOptions`](../RouteOptionsType.md) 型別的部分，將用於配置檔案 [`Route`](../RouteType.md) 實例。

- 型別：

```tsx
Pick<
  RouteOptions,
  'component' | 'pendingComponent' | 'errorComponent' | 'notFoundComponent'
>
```

- [`RouteOptions`](../RouteOptionsType.md)

> ⚠️ 注意：為了讓 `tsr generate` 和 `tsr watch` 正常運作，檔案路由實例必須使用 `Route` 識別符從檔案中匯出。

### 範例

```tsx
import { createLazyFileRoute } from '@tanstack/react-router'

export const Route = createLazyFileRoute('/')({
  component: IndexComponent,
})

function IndexComponent() {
  const data = Route.useLoaderData()
  return <div>{data}</div>
}
```
