---
title: 靜態路由資料
---

在建立路由時，你可以選擇在路由的選項中指定一個 `staticData` 屬性。這個物件可以包含任何你想要的內容，只要它在你建立路由時是同步可用的。

除了能夠從路由本身存取此資料外，你還可以從 `match.staticData` 屬性下的任何比對中存取它。

## 範例

- `posts.tsx`

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts')({
  staticData: {
    customData: 'Hello!',
  },
})
```

然後你可以在任何可以存取路由的地方存取此資料，包括可以映射回其路由的比對。

- `__root.tsx`

```tsx
import { createRootRoute } from '@tanstack/react-router'

export const Route = createRootRoute({
  component: () => {
    const matches = useMatches()

    return (
      <div>
        {matches.map((match) => {
          return <div key={match.id}>{match.staticData.customData}</div>
        })}
      </div>
    )
  },
})
```

## 強制執行靜態資料

如果你想強制執行路由具有靜態資料，你可以使用宣告合併來為路由的靜態選項新增型別：

```tsx
declare module '@tanstack/react-router' {
  interface StaticDataRouteOption {
    customData: string
  }
}
```

現在，如果你嘗試建立一個沒有 `customData` 屬性的路由，你將得到一個型別錯誤：

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts')({
  staticData: {
    // Property 'customData' is missing in type '{ customData: number; }' but required in type 'StaticDataRouteOption'.ts(2741)
  },
})
```

## 可選靜態資料

如果你想讓靜態資料成為可選的，只需在屬性上新增一個 `?`：

```tsx
declare module '@tanstack/react-router' {
  interface StaticDataRouteOption {
    customData?: string
  }
}
```

只要 `StaticDataRouteOption` 上有任何必需的屬性，你就需要傳入一個物件。
