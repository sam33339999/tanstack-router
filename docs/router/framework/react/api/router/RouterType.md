---
id: RouterType
title: Router 型別
---

`Router` 型別用於描述路由器實例。

## `Router` 屬性和方法

`Router` 實例具有以下屬性和方法：

### `.update` 方法

- 型別：`(newOptions: RouterOptions) => void`
- 使用新選項更新路由器實例。

### `state` 屬性

- 型別：[`RouterState`](../RouterStateType.md)
- 路由器的當前狀態。

> ⚠️⚠️⚠️ **`router.state` 始終是最新的，但不是響應式的。如果你在元件中使用 `router.state`，當路由器狀態變更時，元件不會重新渲染。要獲取路由器狀態的響應式版本，請使用 [`useRouterState`](../useRouterStateHook.md) Hook。**

### `.subscribe` 方法

- 型別：`(eventType: TType, fn: ListenerFn<RouterEvents[TType]>) => (event: RouterEvent) => void`
- 訂閱 [`RouterEvent`](../RouterEventsType.md)。
- 返回一個可用於取消訂閱事件的函式。
- 提供給返回函式的回呼將使用發出的事件來呼叫。

### `.matchRoutes` 方法

- 型別：`(pathname: string, locationSearch?: Record<string, any>, opts?: { throwOnError?: boolean; }) => RouteMatch[]`
- 將路徑名稱和搜尋參數與路由器的路由樹進行匹配，並返回路由匹配陣列。
- 如果 `opts.throwOnError` 為 `true`，在匹配過程中發生的任何錯誤都將被拋出（除了在路由匹配的 `error` 屬性中返回之外）。

### `.cancelMatch` 方法

- 型別：`(matchId: string) => void`
- 透過呼叫 `match.abortController.abort()` 取消當前待處理的路由匹配。

### `.cancelMatches` 方法

- 型別：`() => void`
- 透過對每個路由匹配呼叫 `match.abortController.abort()` 來取消所有當前待處理的路由匹配。

### `.buildLocation` 方法

建構一個新的已解析位置物件，可以稍後用於導航到新位置。

- 型別：`(opts: BuildNextOptions) => ParsedLocation`
- 屬性
  - `from`
    - 型別：`string`
    - 可選的
    - 要從中導航的路徑。如果未提供，將使用當前路徑。
  - `to`
    - 型別：`string | number | null`
    - 可選的
    - 要導航到的路徑。如果為 `null`，將使用當前路徑。
  - `params`
    - 型別：`true | Updater<unknown>`
    - 可選的
    - 如果為 `true`，將使用當前參數。如果提供函式，將使用當前參數呼叫該函式，並使用回傳值。
  - `search`
    - 型別：`true | Updater<unknown>`
    - 可選的
    - 如果為 `true`，將使用當前搜尋參數。如果提供函式，將使用當前搜尋參數呼叫該函式，並使用回傳值。
  - `hash`
    - 型別：`true | Updater<string>`
    - 可選的
    - 如果為 `true`，將使用當前雜湊。如果提供函式，將使用當前雜湊呼叫該函式，並使用回傳值。
  - `state`
    - 型別：`true | NonNullableUpdater<ParsedHistoryState, HistoryState>`
    - 可選的
    - 如果為 `true`，將使用當前狀態。如果提供函式，將使用當前狀態呼叫該函式，並使用回傳值。
  - `mask`
    - 型別：`object`
    - 可選的
    - 包含所有相同的 BuildNextOptions，另外還有 `unmaskOnReload`。
    - `unmaskOnReload`
      - 型別：`boolean`
      - 可選的
      - 如果為 `true`，重新載入頁面時將移除路由遮罩。這可以透過在 `Navigate` 選項中設定 `unmaskOnReload` 選項來逐個導航覆寫。

### `.commitLocation` 方法

將新的位置物件提交到瀏覽器歷史記錄。

- 型別
  ```tsx
  type commitLocation = (
    location: ParsedLocation & {
      replace?: boolean
      resetScroll?: boolean
      hashScrollIntoView?: boolean | ScrollIntoViewOptions
      ignoreBlocker?: boolean
    },
  ) => Promise<void>
  ```
- 屬性
  - `location`
    - 型別：[`ParsedLocation`](../ParsedLocationType.md)
    - 必要的
    - 要提交到瀏覽器歷史記錄的位置。
  - `replace`
    - 型別：`boolean`
    - 可選的
    - 預設為 `false`。
    - 如果為 `true`，將使用 `history.replace` 而不是 `history.push` 將位置提交到瀏覽器歷史記錄。
  - `resetScroll`
    - 型別：`boolean`
    - 可選的
    - 預設為 `true`，以便在將位置提交到瀏覽器歷史記錄後將捲軸位置重置為 0,0。
    - 如果為 `false`，將位置提交到歷史記錄後不會將捲軸位置重置為 0,0。
  - `hashScrollIntoView`
    - 型別：`boolean | ScrollIntoViewOptions`
    - 可選的
    - 預設為 `true`，以便在將位置提交到歷史記錄後，將 ID 與雜湊匹配的元素捲動到視圖中。
    - 如果為 `false`，將位置提交到歷史記錄後，不會將 ID 與雜湊匹配的元素捲動到視圖中。
    - 如果提供物件，它將作為選項傳遞給 `scrollIntoView` 方法。
    - 更多有關 `ScrollIntoViewOptions` 的資訊，請參閱 [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)。
  - `ignoreBlocker`
    - 型別：`boolean`
    - 可選的
    - 預設為 `false`。
    - 如果為 `true`，導航將忽略任何可能阻止它的攔截器。

### `.navigate` 方法

導航到新位置。

- 型別
  ```tsx
  type navigate = (options: NavigateOptions) => Promise<void>
  ```

### `.invalidate` 方法

透過強制再次呼叫它們的 `beforeLoad` 和 `load` 函式來使路由匹配失效。

- 型別：`(opts?: {filter?: (d: MakeRouteMatchUnion<TRouter>) => boolean, sync?: boolean, forcePending?: boolean }) => Promise<void>`
- 每當你的載入器資料可能過期或陳舊時，這都很有用。例如，如果你有一個顯示文章列表的路由，並且你有一個從 API 取得文章列表的載入器函式，你可能希望在建立新文章時使該路由的路由匹配失效，以便文章列表始終保持最新。
- 如果未提供 `filter`，所有匹配都將失效
- 如果提供了 `filter`，只有 `filter` 返回 `true` 的匹配才會失效。
- 如果 `sync` 為 true，此函式返回的 Promise 將僅在所有載入器完成後解析。
- 如果 `forcePending` 為 true，失效的匹配將被置於 `'pending'` 狀態，無論它們是否處於 `'error'` 狀態。
- 如果你強制 `reset` 路由器的 `CatchBoundary` 以再次觸發載入器，你可能還想使路由器失效。

### `.clearCache` 方法

移除快取的路由匹配。

- 型別：`(opts?: {filter?: (d: MakeRouteMatchUnion<TRouter>) => boolean}) => void`
- 如果未提供 `filter`，所有快取的匹配都將被移除
- 如果提供了 `filter`，只有 `filter` 返回 `true` 的匹配才會被移除。

### `.load` 方法

載入所有當前匹配的路由匹配，並在它們全部載入並準備好渲染時解析。

> ⚠️⚠️⚠️ **`router.load()` 遵守 `route.staleTime`，如果路由匹配仍然是新的，則不會強制重新載入。如果你需要強制重新載入路由匹配，請改用 `router.invalidate()`。**

- 型別：`(opts?: {sync?: boolean}) => Promise<void>`
- 如果 `sync` 為 true，此函式返回的 Promise 將僅在所有載入器完成後解析。
- 此方法最常見的使用情況是在執行 SSR 時呼叫它，以確保在嘗試將應用程式串流或渲染給客戶端之前，載入當前路由的所有關鍵資料。

### `.preloadRoute` 方法

預載入與提供的 `NavigateOptions` 匹配的所有匹配。

> ⚠️⚠️⚠️ **預載入的路由匹配不會長期儲存在路由器狀態中。它們只儲存到下一次嘗試的導航動作。**

- 型別：`(opts?: NavigateOptions) => Promise<RouteMatch[]>`
- 屬性
  - `opts`
    - 型別：`NavigateOptions`
    - 可選的，預設為當前位置。
    - 將用於確定要預載入哪些路由匹配的選項。
- 回傳值
  - 一個 Promise，解析為所有已預載入的路由匹配陣列。

### `.loadRouteChunk` 方法

載入路由的 JS 程式碼塊。

- 型別：`(route: AnyRoute) => Promise<void>`

### `.matchRoute` 方法

將路徑名稱和搜尋參數與路由器的路由樹進行匹配，如果找到匹配則返回路由匹配的參數，否則返回 false。

- 型別：`(dest: ToOptions, matchOpts?: MatchRouteOptions) => RouteMatch['params'] | false`
- 屬性
  - `dest`
    - 型別：`ToOptions`
    - 必要的
    - 要匹配的目標。
  - `matchOpts`
    - 型別：`MatchRouteOptions`
    - 可選的
    - 將用於匹配目標的選項。
- 回傳值
  - 如果找到匹配，則返回路由匹配的參數。
  - 如果未找到匹配，則返回 `false`。

### `.dehydrate` 方法

將路由器的關鍵狀態脫水為可序列化的物件，可以在初始請求中發送給客戶端。

- 型別：`() => DehydratedRouter`
- 回傳值
  - 包含路由器關鍵狀態的可序列化物件。

### `.hydrate` 方法

從伺服器在初始請求中發送的可序列化物件中水合路由器的關鍵狀態。

- 型別：`(dehydrated: DehydratedRouter) => void`
- 屬性
  - `dehydrated`
    - 型別：`DehydratedRouter`
    - 必要的
    - 從伺服器發送的脫水路由器狀態。
