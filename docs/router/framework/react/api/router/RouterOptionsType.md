---
id: RouterOptions
title: RouterOptions
---

`RouterOptions` 型別包含可用於配置路由器實例的所有選項。

## RouterOptions 屬性

`RouterOptions` 型別接受一個具有以下屬性和方法的物件：

### `routeTree` 屬性

- 型別：`AnyRoute`
- 必填
- 將用於配置路由器實例的路由樹。

### `history` 屬性

- 型別：`RouterHistory`
- 選填
- 將用於管理瀏覽器歷史記錄的 history 物件。如果未提供，將建立並使用新的 `createBrowserHistory` 實例。

### `stringifySearch` 方法

- 型別：`(search: Record<string, any>) => string`
- 選填
- 在生成連結時用於序列化搜尋參數的函式。
- 預設為 `defaultStringifySearch`。

### `parseSearch` 方法

- 型別：`(search: string) => Record<string, any>`
- 選填
- 在解析當前位置時用於解析搜尋參數的函式。
- 預設為 `defaultParseSearch`。

### `search.strict` 屬性

- 型別：`boolean`
- 選填
- 預設為 `false`
- 配置如何處理未知的搜尋參數（= 任何 `validateSearch` 未回傳的參數）。
- 如果為 `false`，將保留未知的搜尋參數。
- 如果為 `true`，將移除未知的搜尋參數。

### `defaultPreload` 屬性

- 型別：`undefined | false | 'intent' | 'viewport' | 'render'`
- 選填
- 預設為 `false`
- 如果為 `false`，路由將不會以任何方式預設預載入。
- 如果為 `'intent'`，當使用者將滑鼠懸停在連結上或在 `<Link>` 上偵測到 `touchstart` 事件時，路由將預設預載入。
- 如果為 `'viewport'`，當路由在瀏覽器視窗內時，將預設預載入。
- 如果為 `'render'`，路由將在渲染到 DOM 中時立即預設預載入。

### `defaultPreloadDelay` 屬性

- 型別：`number`
- 選填
- 預設為 `50`
- 路由在預載入之前必須被懸停或觸碰的延遲時間（毫秒）。

### `defaultComponent` 屬性

- 型別：`RouteComponent`
- 選填
- 預設為 `Outlet`
- 如果未提供元件，路由應使用的預設 `component`。

### `defaultErrorComponent` 屬性

- 型別：`RouteComponent`
- 選填
- 預設為 `ErrorComponent`
- 如果未提供錯誤元件，路由應使用的預設 `errorComponent`。

### `defaultNotFoundComponent` 屬性

- 型別：`NotFoundRouteComponent`
- 選填
- 預設為 `NotFound`
- 如果未提供 notFound 元件，路由應使用的預設 `notFoundComponent`。

### `defaultPendingComponent` 屬性

- 型別：`RouteComponent`
- 選填
- 如果未提供待處理元件，路由應使用的預設 `pendingComponent`。

### `defaultPendingMs` 屬性

- 型別：`number`
- 選填
- 預設為 `1000`
- 如果未提供 pendingMs，路由應使用的預設 `pendingMs`。

### `defaultPendingMinMs` 屬性

- 型別：`number`
- 選填
- 預設為 `500`
- 如果未提供 pendingMinMs，路由應使用的預設 `pendingMinMs`。

### `defaultStaleTime` 屬性

- 型別：`number`
- 選填
- 預設為 `0`
- 如果未提供 staleTime，路由應使用的預設 `staleTime`。

### `defaultPreloadStaleTime` 屬性

- 型別：`number`
- 選填
- 預設為 `30_000` 毫秒（30 秒）
- 如果未提供 preloadStaleTime，路由應使用的預設 `preloadStaleTime`。

### `defaultPreloadGcTime` 屬性

- 型別：`number`
- 選填
- 預設為 `routerOptions.defaultGcTime`，其預設為 30 分鐘。
- 如果未提供 preloadGcTime，路由應使用的預設 `preloadGcTime`。

### `defaultGcTime` 屬性

- 型別：`number`
- 選填
- 預設為 30 分鐘。
- 如果未提供 gcTime，路由應使用的預設 `gcTime`。

### `defaultOnCatch` 屬性

- 型別：`(error: Error, errorInfo: ErrorInfo) => void`
- 選填
- 用於 Router ErrorBoundary 捕獲的錯誤的預設 `onCatch` 處理器

### `disableGlobalCatchBoundary` 屬性

- 型別：`boolean`
- 選填
- 預設為 `false`
- 當為 `true` 時，停用通常包裝所有路由匹配的全域捕獲邊界。這允許未處理的錯誤冒泡到瀏覽器中的頂級錯誤處理器。
- 對於測試工具、錯誤報告服務和除錯場景很有用。

### `defaultViewTransition` 屬性

- 型別：`boolean | ViewTransitionOptions`
- 選填
- 如果為 `true`，路由導航將使用 `document.startViewTransition()` 呼叫。
- 如果為 [`ViewTransitionOptions`](../ViewTransitionOptionsType.md)，路由導航將使用 `document.startViewTransition({update, types})` 呼叫，
  其中 `types` 將是與 `ViewTransitionOptions["types"]` 一起傳遞的字串陣列。如果瀏覽器不支援 viewTransition 類型，
  導航將回退到正常的 `document.startTransition()`，就像傳遞了 `true` 一樣。
- 如果瀏覽器不支援此 API，此選項將被忽略。
- 有關此函式如何運作的更多資訊，請參閱 [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Document/startViewTransition)。
- 有關 viewTransition 類型的更多資訊，請參閱 [Google](https://developer.chrome.com/docs/web-platform/view-transitions/same-document#view-transition-types)

### `defaultHashScrollIntoView` 屬性

- 型別：`boolean | ScrollIntoViewOptions`
- 選填
- 預設為 `true`，因此在位置提交到歷史記錄後，具有與雜湊匹配的 id 的元素將被滾動到視圖中。
- 如果為 `false`，在位置提交到歷史記錄後，具有與雜湊匹配的 id 的元素將不會被滾動到視圖中。
- 如果提供物件，它將作為選項傳遞給 `scrollIntoView` 方法。
- 有關 `ScrollIntoViewOptions` 的更多資訊，請參閱 [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)。

### `caseSensitive` 屬性

- 型別：`boolean`
- 選填
- 預設為 `false`
- 如果為 `true`，所有路由將作為大小寫敏感進行匹配。

### `basepath` 屬性

- 型別：`string`
- 選填
- 預設為 `/`
- 整個路由器的基礎路徑。這對於在子路徑上掛載路由器實例很有用。

### `context` 屬性

- 型別：`any`
- 選填，或者如果根路由是使用 [`createRootRouteWithContext()`](../createRootRouteWithContextFunction.md) 建立的，則為必填。
- 將提供給路由樹中所有路由的根上下文。這可用於向樹中的所有路由提供上下文，而無需單獨提供給每個路由。

### `dehydrate` 方法

- 型別：`() => TDehydrated`
- 選填
- 當路由器被脫水時將呼叫的函式。此函式的回傳值將被序列化並儲存在路由器的脫水狀態中。

### `hydrate` 方法

- 型別：`(dehydrated: TDehydrated) => void`
- 選填
- 當路由器被水合時將呼叫的函式。此函式的回傳值將被序列化並儲存在路由器的脫水狀態中。

### `routeMasks` 屬性

- 型別：`RouteMask[]`
- 選填
- 將用於遮罩路由樹中路由的路由遮罩陣列。路由遮罩是指您在與其配置匹配的路徑不同的路徑上顯示路由，例如共享時將解除遮罩到模態內容而不是模態上下文的模態彈出視窗。

### `unmaskOnReload` 屬性

- 型別：`boolean`
- 選填
- 預設為 `false`
- 如果為 `true`，預設情況下，當頁面重新載入時，路由遮罩將被移除。這可以通過在遮罩上設定 `unmaskOnReload` 選項來按遮罩覆蓋，或通過在 `Navigate` 選項中設定 `unmaskOnReload` 選項來按導航覆蓋。

### `Wrap` 屬性

- 型別：`React.Component`
- 選填
- 將用於包裝整個路由器的元件。這對於向整個路由器提供上下文很有用。應僅使用不渲染 DOM 的元件，如 providers，否則將導致水合錯誤。

**範例**

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  // ...
  Wrap: ({ children }) => {
    return <MyContext.Provider value={myContext}>{children}</MyContext>
  },
})
```

### `InnerWrap` 屬性

- 型別：`React.Component`
- 選填
- 將用於包裝路由器內部內容的元件。這對於向路由器的內部內容提供上下文很有用，其中您還需要訪問路由器上下文和 hooks。應僅使用不渲染 DOM 的元件，如 providers，否則將導致水合錯誤。

**範例**

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  // ...
  InnerWrap: ({ children }) => {
    const routerState = useRouterState()

    return (
      <MyContext.Provider value={myContext}>
        {children}
      </MyContext>
    )
  },
})
```

### `notFoundMode` 屬性

- 型別：`'root' | 'fuzzy'`
- 選填
- 預設為 `'fuzzy'`
- 此屬性控制 TanStack Router 如何處理無法找到路由來匹配當前位置的場景。有關更多資訊，請參閱 [Not Found Errors 指南](../../../guide/not-found-errors.md)。

### `notFoundRoute` 屬性

- **已廢棄**
- 型別：`NotFoundRoute`
- 選填
- 將用作路由樹每個分支的預設未找到路由的路由。這可以通過在分支的根路由上向 `NotFoundRoute` 選項提供未找到路由來按分支覆蓋。

### `trailingSlash` 屬性

- 型別：`'always' | 'never' | 'preserve'`
- 選填
- 預設為 `never`
- 配置如何處理尾部斜線。`'always'` 將在不存在時新增尾部斜線，`'never'` 將在存在時移除尾部斜線，`'preserve'` 將不修改尾部斜線。

### `pathParamsAllowedCharacters` 屬性

- 型別：`Array<';' | ':' | '@' | '&' | '=' | '+' | '$' | ','>`
- 選填
- 配置路徑參數中允許使用哪些 URI 字元，這些字元通常會被 encodeURIComponent 轉義。

### `defaultStructuralSharing` 屬性

- 型別：`boolean`
- 選填
- 預設為 `false`
- 配置細粒度選擇器是否預設啟用結構共享。
- 有關更多資訊，請參閱[渲染最佳化指南](../../../guide/render-optimizations.md)。

### `defaultRemountDeps` 屬性

- 型別：

```tsx
type defaultRemountDeps = (opts: RemountDepsOptions) => any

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
- 將呼叫以確定導航後是否應重新掛載路由元件的預設函式。如果此函式回傳的值與先前不同，則會重新掛載。
- 回傳值需要是 JSON 可序列化的。
- 預設情況下，如果路由元件在導航後保持活動狀態，則不會重新掛載

範例：
如果您想要配置在 `params` 變更時重新掛載所有路由元件，請使用：

```tsx
remountDeps: ({ params }) => params
```
