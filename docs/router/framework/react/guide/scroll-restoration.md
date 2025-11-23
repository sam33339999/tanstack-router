---
id: scroll-restoration
title: 捲動恢復
---

## 錨點/頁面頂部捲動

TanStack Router 開箱即支援**錨點捲動**和**頁面頂部捲動**，無需任何額外配置。

## 捲動至頂部與巢狀可捲動區域

預設情況下，捲動至頂部會模擬瀏覽器的行為，這意味著在導航成功後只有 `window` 本身會捲動到頂部。然而，對於許多應用程式來說，由於進階的版面配置，主要的可捲動區域通常是一個巢狀的 div 或類似元素。如果您希望 TanStack Router 也為您捲動這些主要的可捲動區域，可以使用 `routerOptions.scrollToTopSelectors` 添加選擇器來指定它們：

```tsx
const router = createRouter({
  scrollToTopSelectors: ['#main-scrollable-area'],
})
```

對於無法簡單使用 `document.querySelector(selector)` 解析的複雜選擇器，您可以傳遞回傳 HTML 元素的函式給 `routerOptions.scrollToTopSelectors`：

```tsx
const selector = () =>
  document
    .querySelector('#shadowRootParent')
    ?.shadowRoot?.querySelector('#main-scrollable-area')

const router = createRouter({
  scrollToTopSelectors: [selector],
})
```

這些選擇器是**在 `window` 之外額外處理**的，目前無法停用 `window`。

## 捲動恢復

捲動恢復是指當使用者導航回到頁面時，恢復該頁面的捲動位置的過程。這通常是標準 HTML 網站的內建功能，但對於 SPA 應用程式來說可能難以複製，原因如下：

- SPA 通常使用 `history.pushState` API 進行導航，因此瀏覽器不知道要原生恢復捲動位置
- SPA 有時會非同步渲染內容，因此瀏覽器在內容渲染完成之前不知道頁面的高度
- SPA 有時會使用巢狀可捲動容器來實現特定的版面配置和功能

不僅如此，應用程式中擁有多個可捲動區域是很常見的，而不僅僅是 body。例如，聊天應用程式可能有一個可捲動的側邊欄和一個可捲動的聊天區域。在這種情況下，您會希望獨立恢復這兩個區域的捲動位置。

為了解決這個問題，TanStack Router 提供了一個捲動恢復元件和 hook，為您處理監控、快取和恢復捲動位置的過程。

它透過以下方式實現：

- 監控 DOM 的捲動事件
- 在捲動恢復快取中註冊可捲動區域
- 監聽適當的路由器事件以知道何時快取和恢復捲動位置
- 為快取中的每個可捲動區域儲存捲動位置（包括 `window` 和 `body`）
- 在成功導航後、DOM 繪製之前恢復捲動位置

這聽起來可能很多，但對您來說，就是這麼簡單：

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  scrollRestoration: true,
})
```

> [!NOTE]
> `<ScrollRestoration />` 元件仍然可以使用，但已被棄用。

## 自訂快取鍵值

遵循 Remix 自己的捲動恢復 API，您也可以使用 `getKey` 選項自訂用於快取特定可捲動區域的捲動位置的鍵值。例如，這可以用來強制使用相同的捲動位置，無論使用者的瀏覽器歷史記錄如何。

`getKey` 選項會接收來自 TanStack Router 的相關 `Location` 狀態，並期望您回傳一個字串來唯一識別該狀態的可捲動測量值。

預設的 `getKey` 是 `(location) => location.state.__TSR_key!`，其中 `__TSR_key` 是為歷史記錄中的每個條目產生的唯一鍵值。

> 較舊的版本（`v1.121.34` 之前）使用 `state.key` 作為預設鍵值，但這已被棄用，改用 `state.__TSR_key`。目前，`location.state.key` 仍可用於相容性，但將在下一個主要版本中移除。

## 範例

您可以將捲動同步到路徑名稱：

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  getScrollRestorationKey: (location) => location.pathname,
})
```

您可以有條件地只同步某些路徑，然後對其餘路徑使用鍵值：

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  getScrollRestorationKey: (location) => {
    const paths = ['/', '/chat']
    return paths.includes(location.pathname)
      ? location.pathname
      : location.state.__TSR_key!
  },
})
```

## 防止捲動恢復

有時您可能想要防止捲動恢復發生。要做到這一點，您可以利用以下 API 上可用的 `resetScroll` 選項：

- `<Link resetScroll={false}>`
- `navigate({ resetScroll: false })`
- `redirect({ resetScroll: false })`

當 `resetScroll` 設定為 `false` 時，下一次導航的捲動位置將不會被恢復（如果導航到堆疊中的現有歷史事件），也不會重置到頂部（如果是堆疊中的新歷史事件）。

## 手動捲動恢復

大多數情況下，您不需要做任何特殊處理就能讓捲動恢復正常運作。然而，在某些情況下，您可能需要手動控制捲動恢復。最常見的例子是**虛擬化列表**。

要在整個瀏覽器視窗中手動控制虛擬化列表的捲動恢復：

[//]: # 'VirtualizedWindowScrollRestorationExample'

```tsx
function Component() {
  const scrollEntry = useElementScrollRestoration({
    getElement: () => window,
  })

  // 讓我們使用 TanStack Virtual 來虛擬化一些內容！
  const virtualizer = useWindowVirtualizer({
    count: 10000,
    estimateSize: () => 100,
    // 我們將來自捲動恢復條目的 scrollY 傳遞給虛擬化器
    // 作為初始偏移量
    initialOffset: scrollEntry?.scrollY,
  })

  return (
    <div>
      {virtualizer.getVirtualItems().map(item => (
        ...
      ))}
    </div>
  )
}
```

[//]: # 'VirtualizedWindowScrollRestorationExample'

要手動控制特定元素的捲動恢復，您可以使用 `useElementScrollRestoration` hook 和 `data-scroll-restoration-id` DOM 屬性：

[//]: # 'ManualRestorationExample'

```tsx
function Component() {
  // 我們需要一個唯一的 ID 來對特定元素進行手動捲動恢復
  // 它應該在您的應用程式中對於這個元素盡可能唯一
  const scrollRestorationId = 'myVirtualizedContent'

  // 我們使用該 ID 來取得此元素的捲動條目
  const scrollEntry = useElementScrollRestoration({
    id: scrollRestorationId,
  })

  // 讓我們使用 TanStack Virtual 來虛擬化一些內容！
  const virtualizerParentRef = React.useRef<HTMLDivElement>(null)
  const virtualizer = useVirtualizer({
    count: 10000,
    getScrollElement: () => virtualizerParentRef.current,
    estimateSize: () => 100,
    // 我們將來自捲動恢復條目的 scrollY 傳遞給虛擬化器
    // 作為初始偏移量
    initialOffset: scrollEntry?.scrollY,
  })

  return (
    <div
      ref={virtualizerParentRef}
      // 我們將捲動恢復 ID 傳遞給元素
      // 作為一個自訂屬性，它將被
      // 捲動恢復監視器捕獲
      data-scroll-restoration-id={scrollRestorationId}
      className="flex-1 border rounded-lg overflow-auto relative"
    >
      ...
    </div>
  )
}
```

[//]: # 'ManualRestorationExample'

## 捲動行為

要控制在頁面之間導航時的捲動行為，您可以使用 `scrollRestorationBehavior` 選項。這允許您使頁面之間的轉換立即進行，而不是平滑捲動。捲動恢復行為的全域配置與瀏覽器支援的選項相同，分別是 `smooth`、`instant` 和 `auto`（更多資訊請參閱 [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView#behavior)）。

```tsx
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  scrollRestorationBehavior: 'instant',
})
```
