---
title: 路由器上下文
---

TanStack Router 的路由器上下文是一個非常強大的工具，可用於依賴注入等多種用途。顧名思義，路由器上下文會通過路由器傳遞，並向下傳遞到每個匹配的路由。在層級結構中的每個路由，上下文都可以被修改或新增內容。以下是一些實際使用路由器上下文的方式：

- 依賴注入
  - 你可以提供依賴項（例如載入器函式、資料獲取客戶端、變更服務），讓路由和所有子路由可以存取和使用，而無需直接匯入或建立。
- 麵包屑
  - 雖然每個路由的主要上下文物件會在向下傳遞時合併，但每個路由獨特的上下文也會被儲存，這使得可以將麵包屑或方法附加到每個路由的上下文中。
- 動態元標籤管理
  - 你可以將元標籤附加到每個路由的上下文，然後使用元標籤管理器在使用者瀏覽網站時動態更新頁面上的元標籤。

這些只是路由器上下文的建議用途。你可以將它用於任何你想要的用途！

## 型別化路由器上下文

如同其他所有功能一樣，根路由器上下文是嚴格型別化的。當這個型別沿著路由匹配樹向下合併時，可以透過任何路由的 `beforeLoad` 選項來擴充。要限制根路由器上下文的型別，你必須使用 `createRootRouteWithContext<YourContextTypeHere>()(routeOptions)` 函式來建立新的路由器上下文，而不是使用 `createRootRoute()` 函式來建立根路由。以下是一個範例：

```tsx
import {
  createRootRouteWithContext,
  createRouter,
} from '@tanstack/react-router'

interface MyRouterContext {
  user: User
}

// 使用 routerContext 來建立根路由
const rootRoute = createRootRouteWithContext<MyRouterContext>()({
  component: App,
})

const routeTree = rootRoute.addChildren([
  // ...
])

// 使用 routerContext 來建立路由器
const router = createRouter({
  routeTree,
})
```

> [!TIP]
> `MyRouterContext` 只需要包含將直接傳遞給下方 `createRouter` 的內容。所有在 `beforeLoad` 中新增的其他上下文都會被自動推斷。

## 傳遞初始路由器上下文

路由器上下文會在實例化時傳遞給路由器。你可以透過 `context` 選項將初始路由器上下文傳遞給路由器：

> [!TIP]
> 如果你的上下文有任何必要屬性，而你沒有在初始路由器上下文中傳遞它們，你將會看到 TypeScript 錯誤。如果你的所有上下文屬性都是可選的，你將不會看到 TypeScript 錯誤，傳遞上下文將是可選的。如果你不傳遞路由器上下文，它預設為 `{}`。

```tsx
import { createRouter } from '@tanstack/react-router'

// 使用你建立的 routerContext 來建立路由器
const router = createRouter({
  routeTree,
  context: {
    user: {
      id: '123',
      name: 'John Doe',
    },
  },
})
```

### 使路由器上下文失效

如果你需要使傳遞給路由器的上下文狀態失效，你可以呼叫 `invalidate` 方法來告訴路由器重新計算上下文。當你需要更新上下文狀態並讓路由器為所有路由重新計算上下文時，這非常有用。

```tsx
function useAuth() {
  const router = useRouter()
  const [user, setUser] = useState<User | null>(null)

  useEffect(() => {
    const unsubscribe = auth.onAuthStateChanged((user) => {
      setUser(user)
      router.invalidate()
    })

    return unsubscribe
  }, [])

  return user
}
```

## 使用路由器上下文

一旦你定義了路由器上下文型別，就可以在路由定義中使用它：

```tsx
// src/routes/todos.tsx
export const Route = createFileRoute('/todos')({
  component: Todos,
  loader: ({ context }) => fetchTodosByUserId(context.user.id),
})
```

你甚至可以注入資料獲取和變更的實作本身！事實上，這是非常推薦的做法 😜

讓我們用一個簡單的函式來嘗試獲取一些待辦事項：

```tsx
const fetchTodosByUserId = async ({ userId }) => {
  const response = await fetch(`/api/todos?userId=${userId}`)
  const data = await response.json()
  return data
}

const router = createRouter({
  routeTree: rootRoute,
  context: {
    userId: '123',
    fetchTodosByUserId,
  },
})
```

然後，在你的路由中：

```tsx
// src/routes/todos.tsx
export const Route = createFileRoute('/todos')({
  component: Todos,
  loader: ({ context }) => context.fetchTodosByUserId(context.userId),
})
```

### 那麼外部資料獲取函式庫呢？

```tsx
import {
  createRootRouteWithContext,
  createRouter,
} from '@tanstack/react-router'

interface MyRouterContext {
  queryClient: QueryClient
}

const rootRoute = createRootRouteWithContext<MyRouterContext>()({
  component: App,
})

const queryClient = new QueryClient()

const router = createRouter({
  routeTree: rootRoute,
  context: {
    queryClient,
  },
})
```

然後，在你的路由中：

```tsx
// src/routes/todos.tsx
export const Route = createFileRoute('/todos')({
  component: Todos,
  loader: async ({ context }) => {
    await context.queryClient.ensureQueryData({
      queryKey: ['todos', { userId: user.id }],
      queryFn: fetchTodos,
    })
  },
})
```

## 那麼使用 React Context/Hooks 呢？

當嘗試在路由的 `beforeLoad` 或 `loader` 函式中使用 React Context 或 Hooks 時，重要的是要記住 React 的 [Hooks 規則](https://react.dev/reference/rules/rules-of-hooks)。你不能在非 React 函式中使用 hooks，所以你不能在 `beforeLoad` 或 `loader` 函式中使用 hooks。

那麼，我們如何在路由的 `beforeLoad` 或 `loader` 函式中使用 React Context 或 Hooks 呢？我們可以使用路由器上下文將 React Context 或 Hooks 向下傳遞到路由的 `beforeLoad` 或 `loader` 函式中。

讓我們來看一個設定範例，我們將 `useNetworkStrength` hook 向下傳遞到路由的 `loader` 函式中：

- `src/routes/__root.tsx`

```tsx
// 首先，確保根路由的上下文已型別化
import { createRootRouteWithContext } from '@tanstack/react-router'
import { useNetworkStrength } from '@/hooks/useNetworkStrength'

interface MyRouterContext {
  networkStrength: ReturnType<typeof useNetworkStrength>
}

export const Route = createRootRouteWithContext<MyRouterContext>()({
  component: App,
})
```

在這個範例中，我們會在使用 `<RouterProvider />` 渲染路由器之前實例化 hook。這樣，hook 就會在 React 環境中被呼叫，從而遵守 Hooks 規則。

- `src/router.tsx`

```tsx
import { createRouter } from '@tanstack/react-router'

import { routeTree } from './routeTree.gen'

export const router = createRouter({
  routeTree,
  context: {
    networkStrength: undefined!, // 我們會在 React 環境中設定這個
  },
})
```

- `src/main.tsx`

```tsx
import { RouterProvider } from '@tanstack/react-router'
import { router } from './router'

import { useNetworkStrength } from '@/hooks/useNetworkStrength'

function App() {
  const networkStrength = useNetworkStrength()
  // 將從 hook 返回的值注入到路由器上下文中
  return <RouterProvider router={router} context={{ networkStrength }} />
}

// ...
```

所以現在在我們路由的 `loader` 函式中，我們可以從路由器上下文存取 `networkStrength` hook：

- `src/routes/posts.tsx`

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts')({
  component: Posts,
  loader: ({ context }) => {
    if (context.networkStrength === 'STRONG') {
      // 做某些事情
    }
  },
})
```

## 修改路由器上下文

路由器上下文會沿著路由樹向下傳遞，並在每個路由合併。這意味著你可以在每個路由修改上下文，這些修改將可供所有子路由使用。以下是一個範例：

- `src/routes/__root.tsx`

```tsx
import { createRootRouteWithContext } from '@tanstack/react-router'

interface MyRouterContext {
  foo: boolean
}

export const Route = createRootRouteWithContext<MyRouterContext>()({
  component: App,
})
```

- `src/router.tsx`

```tsx
import { createRouter } from '@tanstack/react-router'

import { routeTree } from './routeTree.gen'

const router = createRouter({
  routeTree,
  context: {
    foo: true,
  },
})
```

- `src/routes/todos.tsx`

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/todos')({
  component: Todos,
  beforeLoad: () => {
    return {
      bar: true,
    }
  },
  loader: ({ context }) => {
    context.foo // true
    context.bar // true
  },
})
```

## 處理累積的路由上下文

上下文，尤其是獨立的路由 `context` 物件，使得為所有匹配的路由累積和處理路由上下文物件變得簡單。以下是一個範例，我們使用所有匹配的路由上下文來生成麵包屑導航：

```tsx
// src/routes/__root.tsx
export const Route = createRootRoute({
  component: () => {
    const matches = useRouterState({ select: (s) => s.matches })

    const breadcrumbs = matches
      .filter((match) => match.context.getTitle)
      .map(({ pathname, context }) => {
        return {
          title: context.getTitle(),
          path: pathname,
        }
      })

    // ...
  },
})
```

使用相同的路由上下文，我們也可以為頁面的 `<head>` 生成標題標籤：

```tsx
// src/routes/__root.tsx
export const Route = createRootRoute({
  component: () => {
    const matches = useRouterState({ select: (s) => s.matches })

    const matchWithTitle = [...matches]
      .reverse()
      .find((d) => d.context.getTitle)

    const title = matchWithTitle?.context.getTitle() || 'My App'

    return (
      <html>
        <head>
          <title>{title}</title>
        </head>
        <body>{/* ... */}</body>
      </html>
    )
  },
})
```
