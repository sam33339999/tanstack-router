---
id: RouteOptionsType
title: RouteOptions 型別
---

`RouteOptions` 型別用於描述建立路由時可以使用的選項。

## RouteOptions 屬性

`RouteOptions` 型別接受一個具有以下屬性的物件：

### `getParentRoute` 方法

- 型別：`() => TParentRoute`
- 必填
- 回傳正在建立的路由的父路由的函式。這是為子路由配置提供完整型別安全性並確保路由樹正確建構所必需的。

### `path` 屬性

- 型別：`string`
- 必填，除非提供 `id` 以將路由配置為無路徑佈局路由
- 將用於匹配路由的路徑區段。

### `id` 屬性

- 型別：`string`
- 選填，但如果未提供 `path` 則為必填
- 如果要將路由配置為無路徑佈局路由，則為路由的唯一識別符。如果提供，路由將不會與位置路徑名匹配，其路由將被展平到其父路由中進行匹配。

### `component` 屬性

- 型別：`RouteComponent` 或 `LazyRouteComponent`
- 選填 - 預設為 `<Outlet />`
- 當路由匹配時要渲染的內容。

### `errorComponent` 屬性

- 型別：`RouteComponent` 或 `LazyRouteComponent`
- 選填 - 預設為 `routerOptions.defaultErrorComponent`
- 當路由遇到錯誤時要渲染的內容。

### `pendingComponent` 屬性

- 型別：`RouteComponent` 或 `LazyRouteComponent`
- 選填 - 預設為 `routerOptions.defaultPendingComponent`
- 如果路由處於待處理狀態且已達到其 pendingMs 閾值時要渲染的內容。

### `notFoundComponent` 屬性

- 型別：`NotFoundRouteComponent` 或 `LazyRouteComponent`
- 選填 - 預設為 `routerOptions.defaultNotFoundComponent`
- 當找不到路由時要渲染的內容。

### `validateSearch` 方法

- 型別：`(rawSearchParams: unknown) => TSearchSchema`
- 選填
- 當此路由匹配時將呼叫的函式，會傳入當前位置的原始搜尋參數並回傳有效的已解析搜尋參數。如果此函式拋出錯誤，路由將進入錯誤狀態，錯誤將在渲染期間拋出。如果此函式不拋出錯誤，其回傳值將用作路由的搜尋參數，回傳型別將被推斷到路由器的其餘部分。
- 可選地，參數型別可以使用 `SearchSchemaInput` 型別標記，如下所示：`(searchParams: TSearchSchemaInput & SearchSchemaInput) => TSearchSchema`。如果存在此標記，`TSearchSchemaInput` 將用於型別化 `<Link />` 和 `navigate()` 的 `search` 屬性，**而不是** `TSearchSchema`。`TSearchSchemaInput` 和 `TSearchSchema` 之間的差異可能很有用，例如，用於表達選填搜尋參數。

### `search.middlewares` 屬性

- 型別：`(({search: TSearchSchema, next: (newSearch: TSearchSchema) => TSearchSchema}) => TSearchSchema)[]`
- 選填
- 搜尋中介軟體是在為路由或其後代生成新連結時轉換搜尋參數的函式。
- 搜尋中介軟體會傳入當前搜尋（如果是第一個執行的中介軟體）或由前一個中介軟體呼叫 `next` 來調用。

### `parseParams` 方法（⚠️ 已廢棄，請改用 `params.parse`）

- 型別：`(rawParams: Record<string, string>) => TParams`
- 選填
- 當此路由匹配時將呼叫的函式，會傳入當前位置的原始參數並回傳有效的已解析參數。如果此函式拋出錯誤，路由將進入錯誤狀態，錯誤將在渲染期間拋出。如果此函式不拋出錯誤，其回傳值將用作路由的參數，回傳型別將被推斷到路由器的其餘部分。

### `stringifyParams` 方法（⚠️ 已廢棄，請改用 `params.stringify`）

- 型別：`(params: TParams) => Record<string, string>`
- 如果提供 `parseParams` 則為必填
- 當使用此路由的已解析參數來建構位置時將呼叫的函式。此函式應回傳 `Record<string, string>` 對映的有效物件。

### `params.parse` 方法

- 型別：`(rawParams: Record<string, string>) => TParams`
- 選填
- 當此路由匹配時將呼叫的函式，會傳入當前位置的原始參數並回傳有效的已解析參數。如果此函式拋出錯誤，路由將進入錯誤狀態，錯誤將在渲染期間拋出。如果此函式不拋出錯誤，其回傳值將用作路由的參數，回傳型別將被推斷到路由器的其餘部分。

### `params.stringify` 方法

- 型別：`(params: TParams) => Record<string, string>`
- 當使用此路由的已解析參數來建構位置時將呼叫的函式。此函式應回傳 `Record<string, string>` 對映的有效物件。

### `beforeLoad` 方法

- 型別：

```tsx
type beforeLoad = (
  opts: RouteMatch & {
    search: TFullSearchSchema
    abortController: AbortController
    preload: boolean
    params: TAllParams
    context: TParentContext
    location: ParsedLocation
    navigate: NavigateFn<AnyRoute> // @deprecated
    buildLocation: BuildLocationFn<AnyRoute>
    cause: 'enter' | 'stay'
  },
) => Promise<TRouteContext> | TRouteContext | void
```

- 選填
- [`ParsedLocation`](../ParsedLocationType.md)
- 此非同步函式在載入路由之前被呼叫。如果在這裡拋出錯誤，路由的載入器將不會被呼叫，路由也不會渲染。如果在導航期間拋出錯誤，導航將被取消，錯誤將被傳遞給 `onError` 函式。如果在預載入事件期間拋出錯誤，錯誤將被記錄到控制台，預載入將失敗。
- 如果此函式回傳一個 promise，路由將進入待處理狀態，並導致渲染暫停直到 promise 解析。如果達到此路由的 pendingMs 閾值，`pendingComponent` 將顯示直到它解析。如果 promise 被拒絕，路由將進入錯誤狀態，錯誤將在渲染期間拋出。
- 如果此函式回傳 `TRouteContext` 物件，該物件將合併到路由的上下文中，並在 `loader` 和其他相關路由元件/方法中可用。
- 通常使用此函式來檢查使用者是否已驗證，如果未驗證則將其重定向到登入頁面。要做到這一點，您可以從此函式回傳或拋出 `redirect` 物件。

> 🚧 `opts.navigate` 已被廢棄，將在下一個主要版本中移除。請改用 `throw redirect({ to: '/somewhere' })`。閱讀更多關於 `redirect` 函式的資訊[在這裡](../redirectFunction.md)。

### `loader` 方法

- 型別：

```tsx
type loader = (
  opts: RouteMatch & {
    abortController: AbortController
    cause: 'preload' | 'enter' | 'stay'
    context: TAllContext
    deps: TLoaderDeps
    location: ParsedLocation
    params: TAllParams
    preload: boolean
    parentMatchPromise: Promise<MakeRouteMatchFromRoute<TParentRoute>>
    navigate: NavigateFn<AnyRoute> // @deprecated
    route: AnyRoute
  },
) => Promise<TLoaderData> | TLoaderData | void
```

- 選填
- [`ParsedLocation`](../ParsedLocationType.md)
- 當路由匹配時會呼叫此非同步函式，並傳遞路由的匹配物件。如果在這裡拋出錯誤，路由將進入錯誤狀態，錯誤將在渲染期間拋出。如果在導航期間拋出錯誤，導航將被取消，錯誤將被傳遞給 `onError` 函式。如果在預載入事件期間拋出錯誤，錯誤將被記錄到控制台，預載入將失敗。
- 如果此函式回傳一個 promise，路由將進入待處理狀態，並導致渲染暫停直到 promise 解析。如果達到此路由的 pendingMs 閾值，`pendingComponent` 將顯示直到它解析。如果 promise 被拒絕，路由將進入錯誤狀態，錯誤將在渲染期間拋出。
- 如果此函式回傳 `TLoaderData` 物件，該物件將儲存在路由匹配上，直到路由匹配不再處於活動狀態。可以在路由匹配的任何子元件中使用 `useLoaderData` hook 來訪問它，在渲染另一個 `<Outlet />` 之前。
- Deps 必須由您的 `loaderDeps` 函式回傳才能出現。

> 🚧 `opts.navigate` 已被廢棄，將在下一個主要版本中移除。請改用 `throw redirect({ to: '/somewhere' })`。閱讀更多關於 `redirect` 函式的資訊[在這裡](../redirectFunction.md)。

### `loaderDeps` 方法

- 型別：

```tsx
type loaderDeps = (opts: { search: TFullSearchSchema }) => Record<string, any>
```

- 選填
- 在匹配此路由之前將呼叫的函式，以向路由匹配提供額外的唯一識別，並作為匹配應何時重新載入的依賴追蹤器。它應回傳任何可序列化的值，可以從一次導航到另一次導航唯一識別路由匹配。
- 預設情況下，路徑參數已用於唯一識別路由匹配，因此在這裡回傳這些參數是不必要的。
- 如果您的路由匹配依賴搜尋參數進行唯一識別，則需要在這裡回傳它們，以便它們可以在 `loader` 的 `deps` 參數中使用。

### `staleTime` 屬性

- 型別：`number`
- 選填
- 預設為 `routerOptions.defaultStaleTime`，其預設為 `0`
- 路由匹配的載入器資料將被視為新鮮的時間量（毫秒）。如果在此時間範圍內再次匹配路由，則不會重新載入其載入器資料。

### `preloadStaleTime` 屬性

- 型別：`number`
- 選填
- 預設為 `routerOptions.defaultPreloadStaleTime`，其預設為 `30_000` 毫秒（30 秒）
- 預載入時，路由匹配的載入器資料將被視為新鮮的時間量（毫秒）。如果在此時間範圍內再次預載入路由匹配，則不會重新載入其載入器資料。如果在此時間範圍內載入（用於導航）路由匹配，則改用正常的 `staleTime`。

### `gcTime` 屬性

- 型別：`number`
- 選填
- 預設為 `routerOptions.defaultGcTime`，其預設為 30 分鐘。
- 路由匹配的載入器資料在預載入或不再使用後將在記憶體中保留的時間量（毫秒）。

### `shouldReload` 屬性

- 型別：`boolean | ((args: LoaderArgs) => boolean)`
- 選填
- 如果為 `false` 或回傳 `false`，路由匹配的載入器資料將不會在後續匹配時重新載入。
- 如果為 `true` 或回傳 `true`，路由匹配的載入器資料將在後續匹配時重新載入。
- 如果為 `undefined` 或回傳 `undefined`，路由匹配的載入器資料將遵守預設的過期-同時-重新驗證行為。

### `caseSensitive` 屬性

- 型別：`boolean`
- 選填
- 如果為 `true`，此路由將作為大小寫敏感進行匹配。

### `wrapInSuspense` 屬性

- 型別：`boolean`
- 選填
- 如果為 `true`，此路由將被強制包裝在 suspense 邊界中，無論從檢查其提供的元件是否找到這樣做的理由。

### `pendingMs` 屬性

- 型別：`number`
- 選填
- 預設為 `routerOptions.defaultPendingMs`，其預設為 `1000`
- 路由在顯示其 `pendingComponent` 之前必須處於待處理狀態的閾值（毫秒）。

### `pendingMinMs` 屬性

- 型別：`number`
- 選填
- 預設為 `routerOptions.defaultPendingMinMs`，其預設為 `500`
- 如果顯示待處理元件，它將顯示的最小時間量（毫秒）。這對於防止待處理元件在螢幕上閃爍一瞬間很有用。

### `preloadMaxAge` 屬性

- 型別：`number`
- 選填
- 預設為 `30_000` 毫秒（30 秒）
- 路由的預載入路由資料將被快取的最大時間量（毫秒）。如果在此時間範圍內未匹配路由，其載入器資料將被丟棄。

### `preSearchFilters` 屬性（⚠️ 已廢棄，請改用 `search.middlewares`）

- 型別：`((search: TFullSearchSchema) => TFullSearchSchema)[]`
- 選填
- 在生成到此路由或其後代的任何新連結時將呼叫的函式陣列。
- 每個函式將使用當前搜尋參數呼叫，並應回傳將用於生成連結的新搜尋參數物件。
- 它有一個 `pre` 前綴，因為它在傳遞給 `navigate`/`Link` 等的使用者提供的函式有機會修改搜尋參數之前被呼叫。

### `postSearchFilters` 屬性（⚠️ 已廢棄，請改用 `search.middlewares`）

- 型別：`((search: TFullSearchSchema) => TFullSearchSchema)[]`
- 選填
- 在生成到此路由或其後代的任何新連結時將呼叫的函式陣列。
- 每個函式將使用當前搜尋參數呼叫，並應回傳將用於生成連結的新搜尋參數物件。
- 它有一個 `post` 前綴，因為它在傳遞給 `navigate`/`Link` 等的使用者提供的函式修改搜尋參數之後被呼叫。

### `onError` 屬性

- 型別：`(error: any) => void`
- 選填
- 當在導航或預載入事件期間拋出錯誤時將呼叫的函式。
- 如果此函式拋出 [`redirect`](../redirectFunction.md)，則路由器將立即處理並應用重定向。

### `onEnter` 屬性

- 型別：`(match: RouteMatch) => void`
- 選填
- 當路由在先前位置未匹配後被匹配並載入時將呼叫的函式。

### `onStay` 屬性

- 型別：`(match: RouteMatch) => void`
- 選填
- 當路由在先前位置已匹配後被匹配並載入時將呼叫的函式。

### `onLeave` 屬性

- 型別：`(match: RouteMatch) => void`
- 選填
- 當路由在先前位置已匹配後不再匹配時將呼叫的函式。

### `onCatch` 屬性

- 型別：`(error: Error, errorInfo: ErrorInfo) => void`
- 選填 - 預設為 `routerOptions.defaultOnCatch`
- 當路由遇到錯誤時捕獲錯誤時將呼叫的函式。

### `remountDeps` 方法

- 型別：

```tsx
type remountDeps = (opts: RemountDepsOptions) => any

interface RemountDepsOptions<
  in out TRouteId,
  in out TFullSearchSchema,
  in out TAllParams,
  in out TLoaderDeps,
> {
  routeId: TRouteId
  search: TFullSearchSchema
  params: TAllParams
  loaderDeps: TLoaderDeps
}
```

- 選填
- 將呼叫以確定導航後是否應重新掛載路由元件的函式。如果此函式回傳的值與先前不同，則會重新掛載。
- 回傳值需要是 JSON 可序列化的。
- 預設情況下，如果路由元件在導航後保持活動狀態，則不會重新掛載。

範例：
如果您想要配置在 `params` 變更時重新掛載路由元件，請使用：

```tsx
remountDeps: ({ params }) => params
```

### `headers` 方法

- 型別：

```tsx
type headers = (opts: {
  matches: Array<RouteMatch>
  match: RouteMatch
  params: TAllParams
  loaderData?: TLoaderData
}) => Promise<Record<string, string>> | Record<string, string>
```

- 選填
- 允許您指定在 SSR 期間渲染此路由時要發送的自訂 HTTP 標頭。該函式接收當前匹配上下文，並應回傳標頭名稱/值對的純物件。

### `head` 方法

- 型別：

```tsx
type head = (ctx: {
  matches: Array<RouteMatch>
  match: RouteMatch
  params: TAllParams
  loaderData?: TLoaderData
}) =>
  | Promise<{
      links?: RouteMatch['links']
      scripts?: RouteMatch['headScripts']
      meta?: RouteMatch['meta']
      styles?: RouteMatch['styles']
    }>
  | {
      links?: RouteMatch['links']
      scripts?: RouteMatch['headScripts']
      meta?: RouteMatch['meta']
      styles?: RouteMatch['styles']
    }
```

- 選填
- 回傳要注入到此路由的文件 `<head>` 中的其他元素。使用它來新增路由級別的 SEO 中繼資料、預載入連結、內聯樣式或自訂腳本。

### `scripts` 方法

- 型別：

```tsx
type scripts = (ctx: {
  matches: Array<RouteMatch>
  match: RouteMatch
  params: TAllParams
  loaderData?: TLoaderData
}) => Promise<RouteMatch['scripts']> | RouteMatch['scripts']
```

- 選填
- 僅回傳 `<script>` 元素的簡寫助手。等同於從 `head` 方法回傳 `scripts` 欄位。

### `codeSplitGroupings` 屬性

- 型別：`Array<Array<'loader' | 'component' | 'pendingComponent' | 'notFoundComponent' | 'errorComponent'>>`
- 選填
- 對路由器如何將路由的延遲載入部分分組到區塊中的細粒度控制。每個內部陣列代表一組在程式碼分割期間將被放置到同一個打包檔中的資源。
