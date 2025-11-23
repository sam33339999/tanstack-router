---
id: RouterStateType
title: RouterState 型別
---

`RouterState` 型別表示路由器內部狀態的形狀。路由器的內部狀態很有用，如果你需要存取路由器的某些內部資訊，例如任何待處理的匹配、路由器是否處於載入狀態等。

```tsx
type RouterState = {
  status: 'pending' | 'idle'
  isLoading: boolean
  isTransitioning: boolean
  matches: Array<RouteMatch>
  pendingMatches: Array<RouteMatch>
  location: ParsedLocation
  resolvedLocation: ParsedLocation
}
```

## RouterState 屬性

`RouterState` 型別包含路由器狀態上可用的所有屬性。

### `status` 屬性

- 型別：`'pending' | 'idle'`
- 路由器的當前狀態。如果路由器處於待處理狀態，則表示它當前正在載入路由或路由器仍在轉換到新路由。

### `isLoading` 屬性

- 型別：`boolean`
- 如果路由器當前正在載入路由或等待路由完成載入，則為 `true`。

### `isTransitioning` 屬性

- 型別：`boolean`
- 如果路由器當前正在轉換到新路由，則為 `true`。

### `matches` 屬性

- 型別：[`Array<RouteMatch>`](../RouteMatchType.md)
- 已解析且當前處於啟用狀態的所有路由匹配的陣列。

### `pendingMatches` 屬性

- 型別：[`Array<RouteMatch>`](../RouteMatchType.md)
- 當前待處理的所有路由匹配的陣列。

### `location` 屬性

- 型別：[`ParsedLocation`](../ParsedLocationType.md)
- 路由器從瀏覽器歷史記錄中解析的最新位置。此位置可能尚未解析和載入。

### `resolvedLocation` 屬性

- 型別：[`ParsedLocation`](../ParsedLocationType.md)
- 路由器已解析和載入的位置。
