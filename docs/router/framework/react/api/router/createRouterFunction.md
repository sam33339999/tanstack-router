---
id: createRouterFunction
title: createRouter 函式
---

`createRouter` 函式接受一個 [`RouterOptions`](../RouterOptionsType.md) 物件並建立一個新的 [`Router`](../RouterClass.md) 實例。

## createRouter 選項

- 型別：[`RouterOptions`](../RouterOptionsType.md)
- 必要的
- 用於配置路由器實例的選項。

## createRouter 回傳值

- 一個 [`Router`](../RouterType.md) 實例。

## 範例

```tsx
import { createRouter, RouterProvider } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

const router = createRouter({
  routeTree,
  defaultPreload: 'intent',
})

export default function App() {
  return <RouterProvider router={router} />
}
```
