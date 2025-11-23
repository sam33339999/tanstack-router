---
id: ViewTransitionOptionsType
title: ViewTransitionOptions 型別
---

`ViewTransitionOptions` 型別用於定義[視圖轉換類型](https://developer.chrome.com/docs/web-platform/view-transitions/same-document#view-transition-types)。

```tsx
interface ViewTransitionOptions {
  types:
    | Array<string>
    | ((locationChangeInfo: {
        fromLocation?: ParsedLocation
        toLocation: ParsedLocation
        pathChanged: boolean
        hrefChanged: boolean
        hashChanged: boolean
      }) => Array<string> | false)
}
```

## ViewTransitionOptions 屬性

`ViewTransitionOptions` 型別接受具有單一屬性的物件：

### `types` 屬性

- 型別：`Array<string> | ((locationChangeInfo: {
  fromLocation?: ParsedLocation
  toLocation: ParsedLocation
  pathChanged: boolean
  hrefChanged: boolean
  hashChanged: boolean
}) => (Array<string> | false))`
- 必要的
- 以下其中之一：
  - 將傳遞給 `document.startViewTransition({update, types})` 呼叫的字串陣列
  - 接受 `locationChangeInfo` 物件並返回以下其中之一的函式：
    - 將傳遞給 `document.startViewTransition({update, types})` 呼叫的字串陣列
    - 或 `false` 以跳過視圖轉換
