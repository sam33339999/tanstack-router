---
id: RouterEventsType
title: RouterEvents 型別
---

`RouterEvents` 型別包含路由器可以發出的所有事件。此型別的每個頂層鍵表示路由器可以發出的事件名稱。鍵的值是事件負載。

```tsx
type RouterEvents = {
  onBeforeNavigate: {
    type: 'onBeforeNavigate'
    fromLocation?: ParsedLocation
    toLocation: ParsedLocation
    pathChanged: boolean
    hrefChanged: boolean
  }
  onBeforeLoad: {
    type: 'onBeforeLoad'
    fromLocation?: ParsedLocation
    toLocation: ParsedLocation
    pathChanged: boolean
    hrefChanged: boolean
  }
  onLoad: {
    type: 'onLoad'
    fromLocation?: ParsedLocation
    toLocation: ParsedLocation
    pathChanged: boolean
    hrefChanged: boolean
  }
  onResolved: {
    type: 'onResolved'
    fromLocation?: ParsedLocation
    toLocation: ParsedLocation
    pathChanged: boolean
    hrefChanged: boolean
  }
  onBeforeRouteMount: {
    type: 'onBeforeRouteMount'
    fromLocation?: ParsedLocation
    toLocation: ParsedLocation
    pathChanged: boolean
    hrefChanged: boolean
  }
  onInjectedHtml: {
    type: 'onInjectedHtml'
    promise: Promise<string>
  }
  onRendered: {
    type: 'onRendered'
    fromLocation?: ParsedLocation
    toLocation: ParsedLocation
  }
}
```

## RouterEvents 屬性

一旦發出事件，事件負載將包含以下屬性。

### `type` 屬性

- 型別：`onBeforeNavigate | onBeforeLoad | onLoad | onBeforeRouteMount | onResolved`
- 事件的型別
- 這對於在監聽器函式中區分事件很有用。

### `fromLocation` 屬性

- 型別：[`ParsedLocation`](../ParsedLocationType.md)
- 路由器正在轉換的來源位置。

### `toLocation` 屬性

- 型別：[`ParsedLocation`](../ParsedLocationType.md)
- 路由器正在轉換到的目標位置。

### `pathChanged` 屬性

- 型別：`boolean`
- 如果路徑在 `fromLocation` 和 `toLocation` 之間發生變化，則為 `true`。

### `hrefChanged` 屬性

- 型別：`boolean`
- 如果 href 在 `fromLocation` 和 `toLocation` 之間發生變化，則為 `true`。

## 範例

```tsx
import { createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

const router = createRouter({ routeTree })

const unsub = router.subscribe('onResolved', (evt) => {
  // ...
})
```
