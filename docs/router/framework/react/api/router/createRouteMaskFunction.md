---
id: createRouteMaskFunction
title: createRouteMask 函式
---

`createRouteMask` 函式是一個輔助函式，可用於建立可以傳遞給 `RouterOptions.routeMasks` 選項的路由遮罩配置。

## createRouteMask 選項

- 型別：[`RouteMask`](../RouteMaskType.md)
- 必要的
- 用於配置路由遮罩的選項

## createRouteMask 回傳值

- 一個具有 [`RouteMask`](../RouteMaskType.md) 型別簽名的物件，可以傳遞給 `RouterOptions.routeMasks` 選項。

## 範例

```tsx
import { createRouteMask, createRouter } from '@tanstack/react-router'

const photoModalToPhotoMask = createRouteMask({
  routeTree,
  from: '/photos/$photoId/modal',
  to: '/photos/$photoId',
  params: true,
})

// 設定路由器實例
const router = createRouter({
  routeTree,
  routeMasks: [photoModalToPhotoMask],
})
```
