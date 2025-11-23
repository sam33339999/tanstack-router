---
title: 導航
---

## 一切都是相對的

信不信由你，應用程式中的每個導航都是**相對的**，即使你沒有使用明確的相對路徑語法（`../../somewhere`）。每當點擊連結或進行命令式導航呼叫時，你總是會有一個**起點**路徑和一個**目的地**路徑，這意味著你正在**從**一個路由導航**到**另一個路由。

TanStack Router 在每次導航時都會記住這個相對導航的恆定概念，所以你會經常在 API 中看到兩個屬性：

- `from` - 起點路由路徑
- `to` - 目的地路由路徑

> ⚠️ 如果沒有提供 `from` 路由路徑，路由器會假設你是從根路由 `/` 導航，並且只會自動完成絕對路徑。畢竟，你需要知道自己從哪裡來，才能知道要去哪裡 😉。

## 共用的導航 API

TanStack Router 中的每個導航和路由匹配 API 都使用相同的核心介面，只有依 API 不同而有些微差異。這意味著你可以一次學會導航和路由匹配，然後在整個函式庫中使用相同的語法和概念。

### `ToOptions` 介面

這是在每個導航和路由匹配 API 中使用的核心 `ToOptions` 介面：

```ts
type ToOptions<
  TRouteTree extends AnyRoute = AnyRoute,
  TFrom extends RoutePaths<TRouteTree> | string = string,
  TTo extends string = '',
> = {
  // `from` 是一個可選的路由 ID 或路徑。如果未提供，則只會自動完成絕對路徑並確保型別安全。為了方便起見，通常會提供你正在渲染的起點路由的 route.fullPath。如果你不知道起點路由，請將此欄位留空並使用絕對路徑或不安全的相對路徑。
  from?: string
  // `to` 可以是絕對路由路徑，或是從 `from` 選項到有效路由路徑的相對路徑。⚠️ 不要將路徑參數、雜湊或搜尋參數插值到 `to` 選項中。請改用 `params`、`search` 和 `hash` 選項。
  to: string
  // `params` 是要插值到 `to` 選項中的路徑參數物件，或是一個提供先前參數並允許你返回新參數的函式。這是將動態參數插值到最終 URL 的唯一方法。根據 `from` 和 `to` 路由，你可能需要提供零個、部分或全部路徑參數。如果有任何必需的參數，TypeScript 會通知你。
  params:
    | Record<string, unknown>
    | ((prevParams: Record<string, unknown>) => Record<string, unknown>)
  // `search` 是查詢參數物件，或是一個提供先前搜尋參數並允許你返回新參數的函式。根據 `from` 和 `to` 路由，你可能需要提供零個、部分或全部查詢參數。如果有任何必需的搜尋參數，TypeScript 會通知你。
  search:
    | Record<string, unknown>
    | ((prevSearch: Record<string, unknown>) => Record<string, unknown>)
  // `hash` 是字串或是一個提供先前雜湊並允許你返回新雜湊的函式。
  hash?: string | ((prevHash: string) => string)
  // `state` 是狀態物件，或是一個提供先前狀態並允許你返回新狀態的函式。狀態儲存在 history API 中，可用於在路由之間傳遞你不想永久儲存在 URL 搜尋參數中的資料。
  state?:
    | Record<string, any>
    | ((prevState: Record<string, unknown>) => Record<string, unknown>)
}
```

> 🧠 每個路由物件都有一個 `to` 屬性，可用作任何導航或路由匹配 API 的 `to`。在可能的情況下，這將允許你避免使用純字串，而是使用型別安全的路由參照：

```tsx
import { Route as aboutRoute } from './routes/about.tsx'

function Comp() {
  return <Link to={aboutRoute.to}>About</Link>
}
```

### `NavigateOptions` 介面

這是擴展 `ToOptions` 的核心 `NavigateOptions` 介面。任何實際執行導航的 API 都會使用此介面：

```ts
export type NavigateOptions<
  TRouteTree extends AnyRoute = AnyRoute,
  TFrom extends RoutePaths<TRouteTree> | string = string,
  TTo extends string = '',
> = ToOptions<TRouteTree, TFrom, TTo> & {
  // `replace` 是一個布林值，決定導航應該替換目前的歷史記錄項目還是推入一個新項目。
  replace?: boolean
  // `resetScroll` 是一個布林值，決定在位置提交到瀏覽器歷史記錄後，是否將捲動位置重設為 0,0。
  resetScroll?: boolean
  // `hashScrollIntoView` 是布林值或物件，決定在位置提交到歷史記錄後，是否將與雜湊匹配的 id 捲動到視野中。
  hashScrollIntoView?: boolean | ScrollIntoViewOptions
  // `viewTransition` 是布林值或函式，決定在導航時瀏覽器是否以及如何呼叫 document.startViewTransition()。
  viewTransition?: boolean | ViewTransitionOptions
  // `ignoreBlocker` 是一個布林值，決定導航是否應忽略任何可能阻止它的攔截器。
  ignoreBlocker?: boolean
  // `reloadDocument` 是一個布林值，決定導航到路由器內部的路由是否會觸發整頁載入，而不是傳統的 SPA 導航。
  reloadDocument?: boolean
  // `href` 是一個字串，可用於取代 `to` 來導航到完整建構的 href，例如指向外部目標。
  href?: string
}
```

### `LinkOptions` 介面

在任何實際 `<a>` 標籤的地方，都可以使用擴展 `NavigateOptions` 的 `LinkOptions` 介面：

```tsx
export type LinkOptions<
  TRouteTree extends AnyRoute = AnyRoute,
  TFrom extends RoutePaths<TRouteTree> | string = string,
  TTo extends string = '',
> = NavigateOptions<TRouteTree, TFrom, TTo> & {
  // 標準錨點標籤的 target 屬性
  target?: HTMLAnchorElement['target']
  // 預設為 `{ exact: false, includeHash: false }`
  activeOptions?: {
    exact?: boolean
    includeHash?: boolean
    includeSearch?: boolean
    explicitUndefined?: boolean
  }
  // 如果設定，將在懸停時預載連結的路由，並快取指定的毫秒數，希望使用者最終會導航到那裡。
  preload?: false | 'intent'
  // 延遲意圖預載指定的毫秒數。如果在此延遲之前意圖退出，預載將被取消。
  preloadDelay?: number
  // 如果為 true，將渲染不帶 href 屬性的連結
  disabled?: boolean
}
```

## 導航 API

現在了解了相對導航和所有介面後，讓我們來談談你可以使用的各種導航 API：

- `<Link>` 元件
  - 產生一個帶有有效 `href` 的實際 `<a>` 標籤，可以點擊，甚至可以 cmd/ctrl + 點擊以在新分頁中開啟
- `useNavigate()` hook
  - 在可能的情況下，應使用 `Link` 元件進行導航，但有時你需要作為副作用的結果命令式地導航。`useNavigate` 返回一個可呼叫的函式來執行即時的客戶端導航。
- `<Navigate>` 元件
  - 不渲染任何內容，並執行即時的客戶端導航。
- `Router.navigate()` 方法
  - 這是 TanStack Router 中最強大的導航 API。與 `useNavigate` 類似，它命令式地導航，但在你可以存取路由器的任何地方都可使用。

⚠️ 這些 API 都不能替代伺服器端重新導向。如果你需要在掛載應用程式之前立即將使用者從一個路由重新導向到另一個路由，請使用伺服器端重新導向，而不是客戶端導航。

## `<Link>` 元件

`Link` 元件是在應用程式中導航的最常見方式。它渲染一個帶有有效 `href` 屬性的實際 `<a>` 標籤，可以點擊，甚至可以 cmd/ctrl + 點擊以在新分頁中開啟。它還支援任何一般的 `<a>` 屬性，包括 `target` 以在新視窗中開啟連結等。

除了 [`LinkOptions`](#linkoptions-介面) 介面外，`Link` 元件還支援以下 props：

```tsx
export type LinkProps<
  TFrom extends RoutePaths<RegisteredRouter['routeTree']> | string = string,
  TTo extends string = '',
> = LinkOptions<RegisteredRouter['routeTree'], TFrom, TTo> & {
  // 為此連結的 `active` 狀態返回額外 props 的函式。這些 props 會覆蓋傳遞給連結的其他 props（`style` 會合併，`className` 會串接）
  activeProps?:
    | FrameworkHTMLAnchorTagAttributes
    | (() => FrameworkHTMLAnchorAttributes)
  // 為此連結的 `inactive` 狀態返回額外 props 的函式。這些 props 會覆蓋傳遞給連結的其他 props（`style` 會合併，`className` 會串接）
  inactiveProps?:
    | FrameworkHTMLAnchorAttributes
    | (() => FrameworkHTMLAnchorAttributes)
}
```

### 絕對連結

讓我們建立一個簡單的靜態連結！

```tsx
import { Link } from '@tanstack/react-router'

const link = <Link to="/about">About</Link>
```

### 動態連結

動態連結是具有動態片段的連結。例如，指向部落格文章的連結可能如下所示：

```tsx
const link = (
  <Link
    to="/blog/post/$postId"
    params={{
      postId: 'my-first-blog-post',
    }}
  >
    Blog Post
  </Link>
)
```

請記住，通常動態片段參數是 `string` 值，但它們也可以是你在路由選項中解析為的任何其他類型。無論哪種方式，類型都會在編譯時進行檢查，以確保你傳遞了正確的類型。

### 相對連結

預設情況下，所有連結都是絕對的，除非提供了 `from` 路由路徑。這意味著上面的連結將始終導航到 `/about` 路由，無論你目前在哪個路由上。

相對連結可以與 `from` 路由路徑結合使用。如果未提供 from 路由路徑，相對路徑將預設為目前啟用的位置。

> [!NOTE]
> 請記住，當作為路由上的方法呼叫 useNavigate 時，例如 `Route.useNavigate`，則 `from` 位置會預先定義為呼叫它的路由。
>
> 另一個常見的陷阱是在無路徑佈局路由中使用此功能時，由於無路徑佈局路由沒有實際路徑，因此 `from` 位置被視為無路徑佈局路由的父級。因此，相對路由將從此父級解析。

```tsx
const postIdRoute = createRoute({
  path: '/blog/post/$postId',
})

const link = (
  <Link from={postIdRoute.fullPath} to="../categories">
    Categories
  </Link>
)
```

如上所示，通常會提供 `route.fullPath` 作為 `from` 路由路徑。這是因為 `route.fullPath` 是一個參照，如果你重構應用程式，它會更新。但是，有時無法直接匯入路由，在這種情況下，可以直接將路由路徑作為字串提供。它仍然會像往常一樣進行型別檢查！

### 特殊的相對路徑：`"."` 和 `".."`

很多時候，你可能想重新載入目前位置或另一個 `from` 路徑，例如，重新執行目前和/或父路由上的載入器，或者可能導航回父路由。這可以透過指定 `to` 路由路徑為 `"."` 來實現，它將重新載入目前位置或提供的 `from` 路徑。

另一個常見的需求是相對於目前位置或另一個路徑向後導航一個路由。透過指定 `to` 路由路徑為 `".."`，導航將解析到目前位置之前的第一個父路由。

```tsx
export const Route = createFileRoute('/posts/$postId')({
  component: PostComponent,
})

function PostComponent() {
  return (
    <div>
      <Link to=".">Reload the current route of /posts/$postId</Link>
      <Link to="..">Navigate back to /posts</Link>
      // 以下都是等價的
      <Link to="/posts">Navigate back to /posts</Link>
      <Link from="/posts" to=".">
        Navigate back to /posts
      </Link>
      // 以下都是等價的
      <Link to="/">Navigate to root</Link>
      <Link from="/posts" to="..">
        Navigate to root
      </Link>
    </div>
  )
}
```

### 搜尋參數連結

搜尋參數是為路由提供額外上下文的好方法。例如，你可能想向搜尋頁面提供搜尋查詢：

```tsx
const link = (
  <Link
    to="/search"
    search={{
      query: 'tanstack',
    }}
  >
    Search
  </Link>
)
```

通常還希望更新單個搜尋參數，而無需提供有關現有路由的任何其他資訊。例如，你可能想更新搜尋結果的頁碼：

```tsx
const link = (
  <Link
    to="."
    search={(prev) => ({
      ...prev,
      page: prev.page + 1,
    })}
  >
    Next Page
  </Link>
)
```

### 搜尋參數型別安全

搜尋參數是一種高度動態的狀態管理機制，因此確保你向搜尋參數傳遞正確的類型非常重要。我們將在後面的章節中詳細介紹如何驗證和確保搜尋參數的型別安全性，以及其他出色的功能！

### 雜湊連結

雜湊連結是連結到頁面特定部分的好方法。例如，你可能想連結到部落格文章的特定部分：

```tsx
const link = (
  <Link
    to="/blog/post/$postId"
    params={{
      postId: 'my-first-blog-post',
    }}
    hash="section-1"
  >
    Section 1
  </Link>
)
```

### 使用可選參數導航

可選路徑參數提供靈活的導航模式，你可以根據需要包含或省略參數。可選參數使用 `{-$paramName}` 語法，並提供對 URL 結構的細緻控制。

#### 參數繼承與移除

使用可選參數導航時，你有兩種主要策略：

**繼承目前參數**
使用 `params: {}` 繼承所有目前的路由參數：

```tsx
// 繼承目前的路由參數
<Link to="/posts/{-$category}" params={{}}>
  All Posts
</Link>
```

**移除參數**
將參數設定為 `undefined` 以明確移除它們：

```tsx
// 移除 category 參數
<Link to="/posts/{-$category}" params={{ category: undefined }}>
  All Posts
</Link>
```

#### 基本的可選參數導航

```tsx
// 使用可選參數導航
<Link
  to="/posts/{-$category}"
  params={{ category: 'tech' }}
>
  Tech Posts
</Link>

// 不使用可選參數導航
<Link
  to="/posts/{-$category}"
  params={{ category: undefined }}
>
  All Posts
</Link>

// 使用參數繼承導航
<Link
  to="/posts/{-$category}"
  params={{}}
>
  Current Category
</Link>
```

#### 函式風格的參數更新

函式風格的參數更新對於可選參數特別有用：

```tsx
// 使用函式語法移除參數
<Link
  to="/posts/{-$category}"
  params={(prev) => ({ ...prev, category: undefined })}
>
  Clear Category
</Link>

// 在保留其他參數的同時更新一個參數
<Link
  to="/articles/{-$category}/{-$slug}"
  params={(prev) => ({ ...prev, category: 'news' })}
>
  News Articles
</Link>

// 有條件地設定參數
<Link
  to="/posts/{-$category}"
  params={(prev) => ({
    ...prev,
    category: someCondition ? 'tech' : undefined
  })}
>
  Conditional Category
</Link>
```

#### 多個可選參數

使用多個可選參數時，你可以混合搭配要包含的參數：

```tsx
// 使用部分可選參數導航
<Link
  to="/posts/{-$category}/{-$slug}"
  params={{ category: 'tech', slug: undefined }}
>
  Tech Posts
</Link>

// 移除所有可選參數
<Link
  to="/posts/{-$category}/{-$slug}"
  params={{ category: undefined, slug: undefined }}
>
  All Posts
</Link>

// 設定多個參數
<Link
  to="/posts/{-$category}/{-$slug}"
  params={{ category: 'tech', slug: 'react-tips' }}
>
  Specific Post
</Link>
```

#### 混合必需和可選參數

可選參數與必需參數可以無縫配合使用：

```tsx
// 必需的 'id'，可選的 'tab'
<Link
  to="/users/$id/{-$tab}"
  params={{ id: '123', tab: 'settings' }}
>
  User Settings
</Link>

// 在保留必需參數的同時移除可選參數
<Link
  to="/users/$id/{-$tab}"
  params={{ id: '123', tab: undefined }}
>
  User Profile
</Link>

// 在混合參數中使用函式風格
<Link
  to="/users/$id/{-$tab}"
  params={(prev) => ({ ...prev, tab: 'notifications' })}
>
  User Notifications
</Link>
```

#### 進階可選參數模式

**前綴和後綴參數**
帶有前綴/後綴的可選參數可用於導航：

```tsx
// 導航到帶有可選名稱的檔案
<Link
  to="/files/prefix{-$name}.txt"
  params={{ name: 'document' }}
>
  Document File
</Link>

// 導航到不帶可選名稱的檔案
<Link
  to="/files/prefix{-$name}.txt"
  params={{ name: undefined }}
>
  Default File
</Link>
```

**所有參數都是可選的**
所有參數都是可選的路由：

```tsx
// 導航到特定日期
<Link
  to="/{-$year}/{-$month}/{-$day}"
  params={{ year: '2023', month: '12', day: '25' }}
>
  Christmas 2023
</Link>

// 導航到部分日期
<Link
  to="/{-$year}/{-$month}/{-$day}"
  params={{ year: '2023', month: '12', day: undefined }}
>
  December 2023
</Link>

// 導航到根路由並移除所有參數
<Link
  to="/{-$year}/{-$month}/{-$day}"
  params={{ year: undefined, month: undefined, day: undefined }}
>
  Home
</Link>
```

#### 搜尋參數和可選參數的導航

可選參數與搜尋參數結合使用效果很好：

```tsx
// 結合可選路徑參數和搜尋參數
<Link
  to="/posts/{-$category}"
  params={{ category: 'tech' }}
  search={{ page: 1, sort: 'newest' }}
>
  Tech Posts - Page 1
</Link>

// 移除路徑參數但保留搜尋參數
<Link
  to="/posts/{-$category}"
  params={{ category: undefined }}
  search={(prev) => prev}
>
  All Posts - Same Filters
</Link>
```

#### 使用可選參數的命令式導航

所有相同的模式都適用於命令式導航：

```tsx
function Component() {
  const navigate = useNavigate()

  const clearFilters = () => {
    navigate({
      to: '/posts/{-$category}/{-$tag}',
      params: { category: undefined, tag: undefined },
    })
  }

  const setCategory = (category: string) => {
    navigate({
      to: '/posts/{-$category}/{-$tag}',
      params: (prev) => ({ ...prev, category }),
    })
  }

  const applyFilters = (category?: string, tag?: string) => {
    navigate({
      to: '/posts/{-$category}/{-$tag}',
      params: { category, tag },
    })
  }
}
```

### 啟用和未啟用的 Props

`Link` 元件支援兩個額外的 props：`activeProps` 和 `inactiveProps`。這些 props 是為連結的 `active` 和 `inactive` 狀態返回額外 props 的函式。除了樣式和類別之外，此處傳遞的所有 props 都會覆蓋傳遞給 `Link` 的原始 props。傳遞的任何樣式或類別都會合併在一起。

以下是一個範例：

```tsx
const link = (
  <Link
    to="/blog/post/$postId"
    params={{
      postId: 'my-first-blog-post',
    }}
    activeProps={{
      style: {
        fontWeight: 'bold',
      },
    }}
  >
    Section 1
  </Link>
)
```

### `data-status` 屬性

除了 `activeProps` 和 `inactiveProps` props 外，`Link` 元件還會在處於啟用狀態時向渲染的元素添加 `data-status` 屬性。此屬性將根據連結的目前狀態為 `active` 或 `undefined`。如果你更喜歡使用資料屬性而不是 props 來設定連結樣式，這會很方便。

### 啟用選項

`Link` 元件帶有一個 `activeOptions` 屬性，該屬性提供了一些選項來確定連結是否處於啟用狀態。以下介面描述了這些選項：

```tsx
export interface ActiveOptions {
  // 如果為 true，則連結只有在目前路由完全匹配 `to` 路由路徑時才會啟用（沒有子路由）
  // 預設為 `false`
  exact?: boolean
  // 如果為 true，則連結只有在目前 URL 雜湊與 `hash` prop 匹配時才會啟用
  // 預設為 `false`
  includeHash?: boolean // 預設為 false
  // 如果為 true，則連結只有在目前 URL 搜尋參數包容性匹配 `search` prop 時才會啟用
  // 預設為 `true`
  includeSearch?: boolean
  // 這會修改 `includeSearch` 行為。
  // 如果為 true，則 `search` 中明確為 `undefined` 的屬性不得出現在目前 URL 搜尋參數中，連結才會啟用。
  // 預設為 `false`
  explicitUndefined?: boolean
}
```

預設情況下，它會檢查結果**路徑名稱**是否為目前路由的前綴。如果提供了任何搜尋參數，它會檢查它們是否_包容性地_匹配目前位置中的參數。預設情況下不檢查雜湊。

例如，如果你在 `/blog/post/my-first-blog-post` 路由上，以下連結將處於啟用狀態：

```tsx
const link1 = (
  <Link to="/blog/post/$postId" params={{ postId: 'my-first-blog-post' }}>
    Blog Post
  </Link>
)
const link2 = <Link to="/blog/post">Blog Post</Link>
const link3 = <Link to="/blog">Blog Post</Link>
```

然而，以下連結將不會處於啟用狀態：

```tsx
const link4 = (
  <Link to="/blog/post/$postId" params={{ postId: 'my-second-blog-post' }}>
    Blog Post
  </Link>
)
```

有些連結通常只有在完全匹配時才處於啟用狀態。一個很好的例子是指向首頁的連結。在這種情況下，你可以傳遞 `exact: true` 選項：

```tsx
const link = (
  <Link to="/" activeOptions={{ exact: true }}>
    Home
  </Link>
)
```

這將確保當你在子路由時連結不會處於啟用狀態。

還有幾個選項需要注意：

- 如果你想在匹配中包含雜湊，可以傳遞 `includeHash: true` 選項
- 如果你**不**想在匹配中包含搜尋參數，可以傳遞 `includeSearch: false` 選項

### 將 `isActive` 傳遞給子元素

`Link` 元件接受一個函式作為其子元素，允許你將其 `isActive` 屬性傳播給子元素。例如，你可以根據父連結是否處於啟用狀態來設定子元件的樣式：

```tsx
const link = (
  <Link to="/blog/post">
    {({ isActive }) => {
      return (
        <>
          <span>My Blog Post</span>
          <icon className={isActive ? 'active' : 'inactive'} />
        </>
      )
    }}
  </Link>
)
```

### 連結預載

`Link` 元件支援在意圖時（目前為懸停或 touchstart）自動預載路由。這可以在路由器選項中配置為預設值（我們很快會詳細討論），或透過向 `Link` 元件傳遞 `preload='intent'` prop。以下是一個範例：

```tsx
const link = (
  <Link to="/blog/post/$postId" preload="intent">
    Blog Post
  </Link>
)
```

啟用預載並且異步路由依賴項（如果有）相對較快時，這個簡單的技巧可以用很少的努力大幅提高應用程式的感知效能。

更好的是，透過使用像 `@tanstack/query` 這樣的快取優先函式庫，如果使用者決定稍後導航到該路由，預載的路由將保留並準備好進行陳舊重新驗證體驗。

### 連結預載延遲

除了預載之外，還有一個可配置的延遲，用於決定使用者必須將滑鼠懸停在連結上多長時間才能觸發基於意圖的預載。預設延遲為 50 毫秒，但你可以透過向 `Link` 元件傳遞 `preloadDelay` prop 來更改此設定，指定你想要等待的毫秒數：

```tsx
const link = (
  <Link to="/blog/post/$postId" preload="intent" preloadDelay={100}>
    Blog Post
  </Link>
)
```

## `useNavigate`

> ⚠️ 由於 `Link` 元件在 `href`、cmd/ctrl + 點擊能力以及啟用/未啟用功能方面的內建優勢，建議對使用者可以互動的任何內容（例如連結、按鈕）使用 `Link` 元件而不是 `useNavigate`。但是，在某些情況下，需要使用 `useNavigate` 來處理副作用導航（例如，導致導航的成功異步操作）。

`useNavigate` hook 返回一個可呼叫的 `navigate` 函式來命令式地導航。這是從副作用（例如成功的異步操作）導航到路由的好方法。以下是一個範例：

```tsx
function Component() {
  const navigate = useNavigate({ from: '/posts/$postId' })

  const handleSubmit = async (e: FrameworkFormEvent) => {
    e.preventDefault()

    const response = await fetch('/posts', {
      method: 'POST',
      body: JSON.stringify({ title: 'My First Post' }),
    })

    const { id: postId } = await response.json()

    if (response.ok) {
      navigate({ to: '/posts/$postId', params: { postId } })
    }
  }
}
```

> 🧠 如上所示，你可以在 hook 呼叫中傳遞 `from` 選項來指定要從中導航的路由。雖然也可以在每次呼叫結果 `navigate` 函式時傳遞它，但建議在此處傳遞它以減少潛在錯誤，也不用輸入那麼多！

### `navigate` 選項

`useNavigate` 返回的 `navigate` 函式接受 [`NavigateOptions` 介面](#navigateoptions-介面)

## `Navigate` 元件

有時候，你可能會發現需要在元件掛載時立即導航。你的第一直覺可能是使用 `useNavigate` 和立即副作用（例如 useEffect），但這是不必要的。相反，你可以渲染 `Navigate` 元件來達到相同的結果：

```tsx
function Component() {
  return <Navigate to="/posts/$postId" params={{ postId: 'my-first-post' }} />
}
```

將 `Navigate` 元件視為在元件掛載時立即導航到路由的方法。這是處理僅客戶端重新導向的好方法。它_絕對不是_在伺服器上負責任地處理伺服器感知重新導向的替代品。

## `router.navigate`

`router.navigate` 方法與 `useNavigate` 返回的 `navigate` 函式相同，並接受相同的 [`NavigateOptions` 介面](#navigateoptions-介面)。與 `useNavigate` hook 不同，它在你的 `router` 實例可用的任何地方都可用，因此是從應用程式中的任何地方命令式導航的好方法，包括在框架之外。

## `useMatchRoute` 和 `<MatchRoute>`

`useMatchRoute` hook 和 `<MatchRoute>` 元件是同一回事，但 hook 更靈活一些。它們都接受標準導航 `ToOptions` 介面作為選項或 props，並在該路由目前匹配時返回 `true/false`。它還有一個方便的 `pending` 選項，如果路由目前處於待處理狀態（例如，路由目前正在轉換到該路由），它將返回 `true`。這對於在使用者導航的位置周圍顯示樂觀 UI 非常有用：

```tsx
function Component() {
  return (
    <div>
      <Link to="/users">
        Users
        <MatchRoute to="/users" pending>
          <Spinner />
        </MatchRoute>
      </Link>
    </div>
  )
}
```

元件版本 `<MatchRoute>` 也可以使用函式作為子元素，在路由匹配時渲染某些內容：

```tsx
function Component() {
  return (
    <div>
      <Link to="/users">
        Users
        <MatchRoute to="/users" pending>
          {(match) => {
            return <Spinner show={match} />
          }}
        </MatchRoute>
      </Link>
    </div>
  )
}
```

hook 版本 `useMatchRoute` 返回一個可以程式化呼叫的函式來檢查路由是否匹配：

```tsx
function Component() {
  const matchRoute = useMatchRoute()

  useEffect(() => {
    if (matchRoute({ to: '/users', pending: true })) {
      console.info('The /users route is matched and pending')
    }
  })

  return (
    <div>
      <Link to="/users">Users</Link>
    </div>
  )
}
```

---

呼！導航的內容真不少！話雖如此，希望你現在對於在應用程式中導航感覺很好。讓我們繼續前進吧！
