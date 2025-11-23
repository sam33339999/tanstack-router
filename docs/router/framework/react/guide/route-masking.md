---
title: 路由遮罩
---

路由遮罩是一種遮罩路由實際 URL 的方式，該 URL 會被保存到瀏覽器的歷史記錄和 URL 列中。這對於你想要顯示與實際導航到的 URL 不同的 URL，然後在分享時（以及可選地在頁面重新載入時）回退到顯示的 URL 的情況很有用。以下是一些範例：

- 導航到一個模態路由，如 `/photo/5/modal`，但將實際 URL 遮罩為 `/photos/5`
- 導航到一個模態路由，如 `/post/5/comments`，但將實際 URL 遮罩為 `/posts/5`
- 導航到一個帶有搜尋參數 `?showLogin=true` 的路由，但將 URL 遮罩為_不_包含搜尋參數
- 導航到一個帶有搜尋參數 `?modal=settings` 的路由，但將 URL 遮罩為 `/settings`

這些情況中的每一個都可以透過路由遮罩來實現，甚至可以擴展以支援更進階的模式，如[平行路由](../parallel-routes.md)。

## 路由遮罩是如何運作的？

> [!IMPORTANT]
> 你**不需要**了解路由遮罩的運作方式就可以使用它。本節適用於那些對它在底層如何運作感到好奇的人。跳到[我如何使用路由遮罩？](#how-do-i-use-route-masking)來學習如何使用它！

路由遮罩利用 `location.state` API 將所需的執行時位置儲存在將被寫入 URL 的位置內部。它將此執行時位置儲存在 `__tempLocation` 狀態屬性下：

```tsx
const location = {
  pathname: '/photos/5',
  search: '',
  hash: '',
  state: {
    key: 'wesdfs',
    __tempKey: 'sadfasd',
    __tempLocation: {
      pathname: '/photo/5/modal',
      search: '',
      hash: '',
      state: {},
    },
  },
}
```

當路由器從歷史記錄中解析一個帶有 `location.state.__tempLocation` 屬性的位置時，它會使用該位置而不是從 URL 解析的位置。這允許你導航到一個路由，如 `/photos/5`，並讓路由器實際導航到 `/photo/5/modal`。當這種情況發生時，歷史位置會被儲存回 `location.maskedLocation` 屬性中，以防我們需要知道**實際 URL** 是什麼。這被使用的一個例子是在 Devtools 中，我們會檢測路由是否被遮罩，並顯示實際 URL 而不是遮罩的 URL！

記住，你不需要擔心這些。這一切都會在底層自動為你處理！

## 我如何使用路由遮罩？

路由遮罩是一個簡單的 API，可以用 2 種方式使用：

- 透過 `<Link>` 和 `navigate()` API 上可用的 `mask` 選項以命令式方式使用
- 透過 Router 的 `routeMasks` 選項以宣告式方式使用

使用任一路由遮罩 API 時，`mask` 選項接受與 `<Link>` 和 `navigate()` API 接受的相同導航物件。這意味著你可以使用你已經熟悉的相同 `to`、`replace`、`state` 和 `search` 選項。唯一的區別是 `mask` 選項將用於遮罩正在導航到的路由的 URL。

> 🧠 mask 選項也是**型別安全**的！這意味著如果你使用 TypeScript，如果你嘗試向 `mask` 選項傳遞無效的導航物件，你將得到型別錯誤。Booyah！

### 命令式路由遮罩

`<Link>` 和 `navigate()` API 都接受一個 `mask` 選項，可用於遮罩正在導航到的路由的 URL。以下是使用 `<Link>` 元件的範例：

```tsx
<Link
  to="/photos/$photoId/modal"
  params={{ photoId: 5 }}
  mask={{
    to: '/photos/$photoId',
    params: {
      photoId: 5,
    },
  }}
>
  Open Photo
</Link>
```

以下是使用 `navigate()` API 的範例：

```tsx
const navigate = useNavigate()

function onOpenPhoto() {
  navigate({
    to: '/photos/$photoId/modal',
    params: { photoId: 5 },
    mask: {
      to: '/photos/$photoId',
      params: {
        photoId: 5,
      },
    },
  })
}
```

### 宣告式路由遮罩

除了命令式 API，你還可以使用 Router 的 `routeMasks` 選項來宣告式地遮罩路由。你可以在 Router 上建立一個路由遮罩來遮罩符合特定模式的路由，而不需要將 `mask` 選項傳遞給每個 `<Link>` 或 `navigate()` 呼叫。以下是使用 `routeMasks` 選項的上述相同路由遮罩的範例：

// 使用以下內容進行下面的範例

```tsx
import { createRouteMask } from '@tanstack/react-router'

const photoModalToPhotoMask = createRouteMask({
  routeTree,
  from: '/photos/$photoId/modal',
  to: '/photos/$photoId',
  params: (prev) => ({
    photoId: prev.photoId,
  }),
})

const router = createRouter({
  routeTree,
  routeMasks: [photoModalToPhotoMask],
})
```

建立路由遮罩時，你需要傳遞至少包含以下內容的 1 個參數：

- `routeTree` - 路由遮罩將應用到的路由樹
- `from` - 路由遮罩將應用到的路由 ID
- `...navigateOptions` - `<Link>` 和 `navigate()` API 接受的標準 `to`、`search`、`params`、`replace` 等選項

> 🧠 `createRouteMask` 選項也是**型別安全**的！這意味著如果你使用 TypeScript，如果你嘗試向 `routeMasks` 選項傳遞無效的路由遮罩，你將得到型別錯誤。

## 分享 URL 時取消遮罩

URL 在分享時會自動取消遮罩，因為一旦 URL 從你瀏覽器的本地歷史堆疊中分離，URL 遮罩資料就不再可用了。基本上，一旦你將 URL 從歷史記錄中複製貼上出來，它的遮罩資料就會遺失...畢竟，這就是遮罩 URL 的目的！

## 本地取消遮罩預設值

**預設情況下，當頁面在本地重新載入時，URL 不會被取消遮罩**。遮罩資料儲存在歷史位置的 `location.state` 屬性中，所以只要歷史位置仍然在你的歷史堆疊的記憶體中，遮罩資料就會可用，URL 會繼續被遮罩。

## 頁面重新載入時取消遮罩

**如上所述，預設情況下，當頁面重新載入時，URL 不會被取消遮罩**。

如果你想在頁面重新載入時在本地取消遮罩 URL，你有 3 個選項，如果傳遞，每個選項都會覆蓋前一個：

- 將 Router 的預設 `unmaskOnReload` 選項設定為 `true`
- 在使用 `createRouteMask()` 建立路由遮罩時從遮罩函式回傳 `unmaskOnReload: true` 選項
- 將 `unmaskOnReload: true` 選項傳遞給 `<Link>` 元件或 `navigate()` API
