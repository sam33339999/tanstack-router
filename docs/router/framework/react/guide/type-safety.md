---
title: 型別安全
---

TanStack Router 的設計目標是在 TypeScript 編譯器和執行時期的限制內，達到最大程度的型別安全。這意味著它不僅是用 TypeScript 撰寫的，而且還能**完整推論所提供的型別，並堅定地將它們傳遞到整個路由體驗中**。

最終，這意味著你可以**撰寫更少的型別**，並且在程式碼演進過程中**更有信心**。

## 路由定義

### 檔案式路由

路由是階層式的，它們的定義也是如此。如果你使用檔案式路由，大部分的型別安全已經為你處理好了。

### 程式碼式路由

如果你直接使用 `Route` 類別，你需要了解如何使用 `Route` 的 `getParentRoute` 選項來確保路由的型別正確。這是因為子路由需要知道**所有**父路由的型別。否則，你從上 3 層的 _layout_ 和 _pathless layout_ 路由中解析出來的珍貴搜尋參數，將會消失在 JS 的虛空中。

所以，別忘了將父路由傳遞給子路由！

```tsx
const parentRoute = createRoute({
  getParentRoute: () => parentRoute,
})
```

## 匯出的 Hook、元件和工具

為了讓路由器的型別能與頂層匯出如 `Link`、`useNavigate`、`useParams` 等一起運作，它們必須穿透 TypeScript 模組邊界，並直接註冊到函式庫中。為此，我們在匯出的 `Register` 介面上使用宣告合併。

```ts
const router = createRouter({
  // ...
})

declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router
  }
}
```

透過將路由器註冊到模組中，你現在可以使用匯出的 hook、元件和工具，並獲得路由器的精確型別。

## 修正元件上下文問題

元件上下文在 React 和其他框架中是一個很棒的工具，用於向元件提供依賴項。然而，如果上下文在元件階層中移動時型別會改變，TypeScript 就無法知道如何推論這些變化。為了解決這個問題，基於上下文的 hook 和元件需要你給它們一個提示，說明它們在哪裡以及如何被使用。

```tsx
export const Route = createFileRoute('/posts')({
  component: PostsComponent,
})

function PostsComponent() {
  // 每個路由都有來自 TanStack Router 的大多數內建 hook 的型別安全版本
  const params = Route.useParams()
  const search = Route.useSearch()

  // 某些 hook 需要來自*整個*路由器的上下文，而不僅僅是當前路由。為了在這裡實現型別安全，
  // 我們必須傳遞 `from` 參數來告訴 hook 我們在路由階層中的相對位置。
  const navigate = useNavigate({ from: Route.fullPath })
  // ... 等等
}
```

每個需要上下文提示的 hook 和元件都會有一個 `from` 參數，你可以在其中傳遞你正在渲染的路由的 ID 或路徑。

> 🧠 快速提示：如果你的元件是程式碼分割的，你可以使用 [getRouteApi 函式](../code-splitting.md#manually-accessing-route-apis-in-other-files-with-the-getrouteapi-helper) 來避免必須傳遞 `Route.fullPath` 以存取型別化的 `useParams()` 和 `useSearch()` hook。

### 如果我不知道路由怎麼辦？如果它是共用元件怎麼辦？

`from` 屬性是可選的，這意味著如果你不傳遞它，你將獲得路由器對可用型別的最佳猜測。通常，這意味著你將獲得路由器中所有路由的所有型別的聯合。

### 如果我傳遞了錯誤的 `from` 路徑怎麼辦？

技術上可能傳遞一個滿足 TypeScript 的 `from`，但在執行時期可能與你正在渲染的實際路由不符。在這種情況下，每個支援 `from` 的 hook 和元件都會檢測你的預期是否與你正在渲染的實際路由不符，並會拋出執行時期錯誤。

### 如果我不知道路由，或者它是共用元件，而且我不能傳遞 `from` 怎麼辦？

如果你正在渲染一個跨多個路由共用的元件，或者你正在渲染一個不在路由內的元件，你可以傳遞 `strict: false` 而不是 `from` 選項。這不僅會消除執行時期錯誤，還會為你正在呼叫的潛在 hook 提供寬鬆但準確的型別。一個很好的例子是從共用元件呼叫 `useSearch`：

```tsx
function MyComponent() {
  const search = useSearch({ strict: false })
}
```

在這種情況下，`search` 變數將被型別化為路由器中所有路由的所有可能搜尋參數的聯合。

## 路由器上下文

路由器上下文非常有用，因為它是終極的階層式依賴注入。你可以向路由器以及它渲染的每一個路由提供上下文。當你建立這個上下文時，TanStack Router 會將它與路由階層向下合併，使每個路由都能存取其所有父路由的上下文。

`createRootRouteWithContext` 工廠會建立一個具有實例化型別的新路由器，這會要求你向路由器履行相同的型別契約，並且還會確保你的上下文在整個路由樹中都被正確地型別化。

```tsx
const rootRoute = createRootRouteWithContext<{ whateverYouWant: true }>()({
  component: App,
})

const routeTree = rootRoute.addChildren([
  // ... 所有子路由都可以在其上下文中存取 `whateverYouWant`
])

const router = createRouter({
  routeTree,
  context: {
    // 現在需要傳遞這個
    whateverYouWant: true,
  },
})
```

## 效能建議

隨著應用程式規模的擴大，TypeScript 檢查時間自然會增加。當你的應用程式規模擴大時，有一些事情要記住，以降低 TS 檢查時間。

### 只推論你需要的型別

客戶端資料快取（TanStack Query 等）的一個很好的模式是預先載入資料。例如，使用 TanStack Query，你可能有一個在 `loader` 中呼叫 `queryClient.ensureQueryData` 的路由。

```tsx
export const Route = createFileRoute('/posts/$postId/deep')({
  loader: ({ context: { queryClient }, params: { postId } }) =>
    queryClient.ensureQueryData(postQueryOptions(postId)),
  component: PostDeepComponent,
})

function PostDeepComponent() {
  const params = Route.useParams()
  const data = useSuspenseQuery(postQueryOptions(params.postId))

  return <></>
}
```

這看起來可能沒問題，對於小型路由樹，你可能不會注意到任何 TS 效能問題。然而在這種情況下，TS 必須推論載入器的回傳型別，儘管它從未在你的路由中使用過。如果載入器資料是一個複雜的型別，並且有許多以這種方式預先載入的路由，它可能會降低編輯器效能。在這種情況下，改變非常簡單，讓 TypeScript 推論 Promise<void>。

```tsx
export const Route = createFileRoute('/posts/$postId/deep')({
  loader: async ({ context: { queryClient }, params: { postId } }) => {
    await queryClient.ensureQueryData(postQueryOptions(postId))
  },
  component: PostDeepComponent,
})

function PostDeepComponent() {
  const params = Route.useParams()
  const data = useSuspenseQuery(postQueryOptions(params.postId))

  return <></>
}
```

這樣載入器資料就永遠不會被推論，它將推論移出路由樹，到你第一次使用 `useSuspenseQuery` 時。

### 盡可能縮小到相關路由

考慮以下 `Link` 的使用方式：

```tsx
<Link to=".." search={{ page: 0 }} />
<Link to="." search={{ page: 0 }} />
```

**這些範例對 TS 效能不利**。這是因為 `search` 解析為所有路由的所有 `search` 參數的聯合，而 TS 必須檢查你傳遞給 `search` 屬性的任何內容是否符合這個可能很大的聯合。隨著應用程式的增長，這個檢查時間將與路由數量和搜尋參數的數量成線性增長。我們已經盡力為這種情況進行優化（TypeScript 通常會執行一次這項工作並快取它），但針對這個大型聯合的初始檢查是昂貴的。這也適用於 `params` 和其他 API，如 `useSearch`、`useParams`、`useNavigate` 等。

相反，你應該嘗試使用 `from` 或 `to` 縮小到相關路由。

```tsx
<Link from={Route.fullPath} to=".." search={{page: 0}} />
<Link from="/posts" to=".." search={{page: 0}} />
```

請記住，你總是可以將聯合傳遞給 `to` 或 `from` 來縮小你感興趣的路由。

```tsx
const from: '/posts/$postId/deep' | '/posts/' = '/posts/'
<Link from={from} to='..' />
```

你也可以將分支傳遞給 `from`，以僅將 `search` 或 `params` 解析為來自該分支的任何後代：

```tsx
const from = '/posts'
<Link from={from} to='..' />
```

`/posts` 可以是一個具有許多後代的分支，這些後代共用相同的 `search` 或 `params`。

### 考慮使用 `addChildren` 的物件語法

路由通常具有 `params`、`search`、`loaders` 或 `context`，甚至可以引用外部依賴項，這些依賴項在 TS 推論上也很繁重。對於這樣的應用程式，使用物件建立路由樹可能比元組更有效能。

`createChildren` 也可以接受物件。對於具有複雜路由和外部函式庫的大型路由樹，物件可以比大型元組更快地進行 TS 型別檢查。效能提升取決於你的專案、你擁有的外部依賴項以及這些函式庫的型別的撰寫方式。

```tsx
const routeTree = rootRoute.addChildren({
  postsRoute: postsRoute.addChildren({ postRoute, postsIndexRoute }),
  indexRoute,
})
```

請注意，這種語法更冗長，但具有更好的 TS 效能。使用檔案式路由時，路由樹會為你生成，因此冗長的路由樹不是問題。

### 避免在未縮小的情況下使用內部型別

你可能想要重複使用公開的型別，這很常見。例如，你可能會想像這樣使用 `LinkProps`：

```tsx
const props: LinkProps = {
  to: '/posts/',
}

return (
  <Link {...props}>
)
```

**這對 TS 效能非常不利**。這裡的問題是 `LinkProps` 沒有型別參數，因此是一個極大的型別。它包含 `search`，這是所有 `search` 參數的聯合，它包含 `params`，這是所有 `params` 的聯合。當將這個物件與 `Link` 合併時，它將對這個巨大的型別進行結構比較。

相反，你可以使用 `as const satisfies` 來推論精確的型別，而不是直接使用 `LinkProps` 以避免巨大的檢查：

```tsx
const props = {
  to: '/posts/',
} as const satisfies LinkProps

return (
  <Link {...props}>
)
```

由於 `props` 不是 `LinkProps` 型別，因此這個檢查更便宜，因為型別更精確。你還可以透過縮小 `LinkProps` 來進一步改善型別檢查：

```tsx
const props = {
  to: '/posts/',
} as const satisfies LinkProps<RegisteredRouter, string '/posts/'>

return (
  <Link {...props}>
)
```

這更快，因為我們正在檢查縮小的 `LinkProps` 型別。

你也可以使用這個來縮小 `LinkProps` 的型別，以作為函式的屬性或參數：

```tsx
export const myLinkProps = [
  {
    to: '/posts',
  },
  {
    to: '/posts/$postId',
    params: { postId: 'postId' },
  },
] as const satisfies ReadonlyArray<LinkProps>

export type MyLinkProps = (typeof myLinkProps)[number]

const MyComponent = (props: { linkProps: MyLinkProps }) => {
  return <Link {...props.linkProps} />
}
```

這比在元件中直接使用 `LinkProps` 更快，因為 `MyLinkProps` 是一個更精確的型別。

另一個解決方案是不使用 `LinkProps`，而是提供控制反轉來渲染一個縮小到特定路由的 `Link` 元件。渲染屬性是一種很好的方法，可以將控制反轉給元件的使用者：

```tsx
export interface MyComponentProps {
  readonly renderLink: () => React.ReactNode
}

const MyComponent = (props: MyComponentProps) => {
  return <div>{props.renderLink()}</div>
}

const Page = () => {
  return <MyComponent renderLink={() => <Link to="/absolute" />} />
}
```

這個特定的範例非常快，因為我們已經將導航位置的控制反轉給了元件的使用者。`Link` 被縮小到我們想要導航到的確切路由。
