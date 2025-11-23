---
id: RouteType
title: Route 型別
---

`Route` 型別用於描述路由實例。

## `Route` 屬性和方法

`Route` 實例具有以下屬性和方法：

### `.addChildren` 方法

- 型別：`(children: Route[]) => this`
- 將子路由新增到路由實例，並返回路由實例（但會更新型別以反映新的子路由）。

### `.update` 方法

- 型別：`(options: Partial<UpdatableRouteOptions>) => this`
- 使用新選項更新路由實例，並返回路由實例（但會更新型別以反映新選項）。
- 在某些情況下，在建立路由實例後更新其選項可能很有用，以避免循環型別引用。
- ...`RouteApi` 方法

### `.lazy` 方法

- 型別：`(lazyImporter: () => Promise<Partial<UpdatableRouteOptions>>) => this`
- 使用新的延遲匯入器更新路由實例，該匯入器將在載入路由時延遲解析。這對於程式碼分割很有用。

### ...`RouteApi` 方法

- [`RouteApi`](../RouteApiType.md) 的所有方法都可用。
