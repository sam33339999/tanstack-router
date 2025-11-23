---
id: RouteMaskType
title: RouteMask 型別
---

`RouteMask` 型別擴展了 [`ToOptions`](../ToOptionsType.md) 型別，並具有建立路由遮罩所需的其他屬性。

## RouteMask 屬性

`RouteMask` 型別接受具有以下屬性的物件：

### `...ToOptions`

- 型別：[`ToOptions`](../ToOptionsType.md)
- 必要的
- 用於配置路由遮罩的選項

### `options.routeTree`

- 型別：`TRouteTree`
- 必要的
- 此路由遮罩將支援的路由樹

### `options.unmaskOnReload`

- 型別：`boolean`
- 可選的
- 如果為 `true`，重新載入頁面時將移除路由遮罩
