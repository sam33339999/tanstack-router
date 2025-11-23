---
title: 自動程式碼分割
---

TanStack Router 中的自動程式碼分割功能允許你透過延遲載入路由元件及其相關資料來優化應用程式的打包大小。這對於大型應用程式特別有用，你希望透過只載入當前路由所需的程式碼來最小化初始載入時間。

要啟用此功能，只需在打包工具外掛程式配置中將 `autoCodeSplitting` 選項設定為 `true`。這使路由器能夠自動處理路由的程式碼分割，而無需任何額外設定。

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackRouter } from '@tanstack/router-plugin/vite'

export default defineConfig({
  plugins: [
    tanstackRouter({
      autoCodeSplitting: true, // 啟用自動程式碼分割
    }),
  ],
})
```

但這只是開始！TanStack Router 的自動程式碼分割不僅易於啟用，而且還提供強大的自訂選項，讓你可以客製化路由如何分割成區塊。這使你能夠根據特定需求和使用模式來優化應用程式的效能。

## 它是如何運作的？

TanStack Router 的自動程式碼分割透過在「開發」和「建置」時轉換你的路由檔案來運作。它會重寫路由定義以使用元件和載入器的延遲載入包裝器，這允許打包工具將這些屬性分組到單獨的區塊中。

> [!TIP]
> **區塊（chunk）** 是一個包含應用程式部分程式碼的檔案，可以按需載入。這有助於透過只載入當前路由所需的程式碼來減少應用程式的初始載入時間。

因此，當你的應用程式載入時，它不會包含每個路由的所有程式碼。相反，它只包含最初需要的路由的程式碼。當使用者瀏覽你的應用程式時，額外的區塊會按需載入。

這一切都無縫進行，無需你手動分割程式碼或管理延遲載入。TanStack Router 打包工具外掛程式會處理一切，確保你的路由從一開始就針對效能進行了優化。

### 轉換過程

當你啟用自動程式碼分割時，打包工具外掛程式會使用靜態程式碼分析來查看你路由檔案中的程式碼，並將它們轉換為優化的輸出。

此轉換過程在處理每個路由檔案時會產生兩個關鍵輸出：

1. **參考檔案**：打包工具外掛程式會取用你的原始路由檔案（例如 `posts.route.tsx`），並修改像 `component` 或 `pendingComponent` 這樣的屬性值，以使用特殊的延遲載入包裝器，稍後會擷取實際程式碼。這些包裝器指向一個「虛擬」檔案，打包工具稍後會解析它。
2. **虛擬檔案**：當打包工具看到對這些虛擬檔案之一的請求時（例如 `posts.route.tsx?tsr-split=component`），它會攔截它以生成一個新的、最小的即時檔案，該檔案_只_包含請求屬性的程式碼（例如，只有 `PostsComponent`）。

此過程確保你的原始程式碼保持乾淨和可讀，同時實際打包的輸出針對初始打包大小進行了優化。

### 什麼會被程式碼分割？

決定將什麼分割到單獨的區塊對於優化應用程式的效能至關重要。TanStack Router 使用一個稱為「**分割分組（Split Groupings）**」的概念來確定路由的不同部分應該如何打包在一起。

分割分組是屬性陣列，告訴 TanStack Router 如何將路由的不同部分打包在一起。每個分組都是你想要打包到單個延遲載入區塊中的屬性名稱列表。

可分割的屬性有：

- `component`
- `errorComponent`
- `pendingComponent`
- `notFoundComponent`
- `loader`

預設情況下，TanStack Router 使用以下分割分組：

```sh
[
  ['component'],
  ['errorComponent'],
  ['notFoundComponent']
]
```

這意味著它為每個路由建立三個單獨的延遲載入區塊。結果是：

- 一個用於主元件
- 一個用於錯誤元件
- 一個用於未找到元件。

### 分割規則

為了使自動程式碼分割正常運作，有一些規則以確保此過程可以可靠且可預測地發生。

#### 不要匯出路由屬性

像 `component`、`loader` 等路由屬性不應從路由檔案中匯出。匯出這些屬性會導致它們被打包到主應用程式打包中，這意味著它們不會被程式碼分割。

```tsx
import { createRoute } from '@tanstack/react-router'

export const Route = createRoute('/posts')({
  // ...
  notFoundComponent: PostsNotFoundComponent,
})

// ❌ 不要這樣做！
// 匯出 notFoundComponent 會阻止它被程式碼分割
// 並會被包含在主打包中。
export function PostsNotFoundComponent() {
  // ❌
  // ...
}

function PostsNotFoundComponent() {
  // ✅
  // ...
}
```

**就這樣！** 沒有其他限制。你可以像平常一樣在路由檔案中使用任何其他 JavaScript 或 TypeScript 功能。如果遇到任何問題，請在 GitHub 上[開啟一個 issue](https://github.com/tanstack/router/issues)。

## 精細控制

對於大多數應用程式來說，使用 `autoCodeSplitting: true` 的預設行為就足夠了。但是，TanStack Router 提供了多個選項來自訂路由如何分割成區塊，使你能夠針對特定用例或效能需求進行優化。

### 全域程式碼分割行為（`defaultBehavior`）

你可以透過在打包工具外掛程式配置中更改 `defaultBehavior` 選項來改變 TanStack Router 分割路由的方式。這允許你定義路由的不同屬性應該如何打包在一起。

例如，要將所有與 UI 相關的元件打包到單個區塊中，你可以這樣配置：

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackRouter } from '@tanstack/router-plugin/vite'

export default defineConfig({
  plugins: [
    tanstackRouter({
      autoCodeSplitting: true,
      codeSplittingOptions: {
        defaultBehavior: [
          [
            'component',
            'pendingComponent',
            'errorComponent',
            'notFoundComponent',
          ], // 將所有 UI 元件打包在一起
        ],
      },
    }),
  ],
})
```

### 進階程式化控制（`splitBehavior`）

對於複雜的規則集，你可以在 vite 配置中使用 `splitBehavior` 函式，以程式化方式定義路由應該如何根據其 `routeId` 分割成區塊。此函式允許你實作自訂邏輯來將屬性分組在一起，為你提供對程式碼分割行為的精細控制。

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackRouter } from '@tanstack/router-plugin/vite'

export default defineConfig({
  plugins: [
    tanstackRouter({
      autoCodeSplitting: true,
      codeSplittingOptions: {
        splitBehavior: ({ routeId }) => {
          // 對於 /posts 下的所有路由，將載入器和元件打包在一起
          if (routeId.startsWith('/posts')) {
            return [['loader', 'component']]
          }
          // 所有其他路由將使用 `defaultBehavior`
        },
      },
    }),
  ],
})
```

### 每個路由的覆蓋（`codeSplitGroupings`）

為了獲得最終控制，你可以透過新增 `codeSplitGroupings` 屬性直接在路由檔案內覆蓋全域配置。這對於具有獨特優化需求的路由很有用。

```tsx
// src/routes/posts.route.tsx
import { createFileRoute } from '@tanstack/react-router'
import { loadPostsData } from './-heavy-posts-utils'

export const Route = createFileRoute('/posts')({
  // 對於這個特定路由，將載入器和元件打包在一起。
  codeSplitGroupings: [['loader', 'component']],
  loader: () => loadPostsData(),
  component: PostsComponent,
})

function PostsComponent() {
  // ...
}
```

這將為這個特定路由建立一個包含 `loader` 和 `component` 的單個區塊，覆蓋打包工具配置中定義的預設行為和任何程式化分割行為。

### 配置順序很重要

本指南到目前為止已經描述了三種不同的方式來配置 TanStack Router 如何將路由分割成區塊。

為了確保不同的配置不會相互衝突，TanStack Router 使用以下優先順序：

1. **每個路由的覆蓋**：路由檔案內的 `codeSplitGroupings` 屬性具有最高優先權。這允許你為個別路由定義特定的分割分組。
2. **程式化分割行為**：打包工具配置中的 `splitBehavior` 函式允許你根據路由的 `routeId` 定義路由應該如何分割的自訂邏輯。
3. **預設行為**：打包工具配置中的 `defaultBehavior` 選項作為任何沒有特定覆蓋或自訂邏輯定義的路由的備援。這是適用於所有路由的基本配置，除非被覆蓋。

### 分割資料載入器

`loader` 函式負責擷取路由所需的資料。預設情況下，它會被打包到你的「參考檔案」中並在初始打包中載入。但是，如果你想進一步優化，你也可以將 `loader` 分割到它自己的區塊中。

> [!CAUTION]
> 將 `loader` 移動到它自己的區塊是一種**效能權衡**。它會在擷取資料之前引入額外的伺服器往返，這可能導致較慢的初始頁面載入。這是因為 `loader` **必須**在路由可以渲染其元件之前被擷取和執行。
> 因此，我們建議將 `loader` 保留在初始打包中，除非你有特定原因要分割它。

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackRouter } from '@tanstack/router-plugin/vite'

export default defineConfig({
  plugins: [
    tanstackRouter({
      autoCodeSplitting: true,
      codeSplittingOptions: {
        defaultBehavior: [
          ['loader'], // 載入器將在它自己的區塊中
          ['component'],
          // ... 其他元件分組
        ],
      },
    }),
  ],
})
```

我們強烈不建議分割 `loader`，除非你有需要它的特定用例。在大多數情況下，不分割 `loader` 並將其保留在主打包中是效能的最佳選擇。
