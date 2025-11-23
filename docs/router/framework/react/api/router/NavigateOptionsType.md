---
id: NavigateOptionsType
title: NavigateOptions 型別
---

`NavigateOptions` 型別用於描述在 TanStack Router 中描述導航動作時可以使用的選項。

```tsx
type NavigateOptions = ToOptions & {
  replace?: boolean
  resetScroll?: boolean
  hashScrollIntoView?: boolean | ScrollIntoViewOptions
  viewTransition?: boolean | ViewTransitionOptions
  ignoreBlocker?: boolean
  reloadDocument?: boolean
  href?: string
}
```

## NavigateOptions 屬性

`NavigateOptions` 物件接受以下屬性：

### `replace`

- 型別：`boolean`
- 選填
- 預設為 `false`。
- 如果為 `true`，將使用 `history.replace` 而不是 `history.push` 將位置提交到瀏覽器歷史記錄。

### `resetScroll`

- 型別：`boolean`
- 選填
- 預設為 `true`，因此在位置提交到瀏覽器歷史記錄後，滾動位置將重置為 0,0。
- 如果為 `false`，在位置提交到歷史記錄後，滾動位置將不會重置為 0,0。

### `hashScrollIntoView`

- 型別：`boolean | ScrollIntoViewOptions`
- 選填
- 預設為 `true`，因此在位置提交到歷史記錄後，具有與雜湊匹配的 id 的元素將被滾動到視圖中。
- 如果為 `false`，在位置提交到歷史記錄後，具有與雜湊匹配的 id 的元素將不會被滾動到視圖中。
- 如果提供物件，它將作為選項傳遞給 `scrollIntoView` 方法。
- 有關 `ScrollIntoViewOptions` 的更多資訊，請參閱 [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)。

### `viewTransition`

- 型別：`boolean | ViewTransitionOptions`
- 選填
- 預設為 `false`。
- 如果為 `true`，導航將使用 `document.startViewTransition()` 呼叫。
- 如果為 [`ViewTransitionOptions`](../ViewTransitionOptionsType.md)，路由導航將使用 `document.startViewTransition({update, types})` 呼叫，其中 `types` 將決定與 `ViewTransitionOptions["types"]` 一起傳遞的字串陣列。如果瀏覽器不支援 viewTransition 類型，導航將回退到正常的 `document.startTransition()`，就像傳遞了 `true` 一樣。
- 如果瀏覽器不支援此 API，此選項將被忽略。
- 有關此函式如何運作的更多資訊，請參閱 [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Document/startViewTransition)。
- 有關 viewTransition 類型的更多資訊，請參閱 [Google](https://developer.chrome.com/docs/web-platform/view-transitions/same-document#view-transition-types)

### `ignoreBlocker`

- 型別：`boolean`
- 選填
- 預設為 `false`。
- 如果為 `true`，導航將忽略任何可能阻止它的阻擋器。

### `reloadDocument`

- 型別：`boolean`
- 選填
- 預設為 `false`。
- 如果為 `true`，導航到路由器內部的路由將觸發完整的頁面載入，而不是傳統的 SPA 導航。

### `href`

- 型別：`string`
- 選填
- 這可以用來代替 `to` 導航到完全建構的 href，例如指向外部目標。

- [`ToOptions`](../ToOptionsType.md)
