---
title: 查詢參數
---

與 TanStack Query 如何讓處理 React 和 Solid 應用程式中的伺服器狀態變得輕而易舉類似，TanStack Router 旨在釋放應用程式中 URL 查詢參數的強大功能。

> 🧠 如果你使用的是非常舊的瀏覽器，如 IE11，你可能需要為 `URLSearchParams` 使用 polyfill。

## 為什麼不直接使用 `URLSearchParams`？

我們理解，你最近聽到很多「使用平台原生功能」的建議，而且在大多數情況下，我們也同意。然而，我們也認為重要的是要認識到平台在更進階的使用場景中的不足之處，而我們相信 `URLSearchParams` 就是這些情況之一。

傳統的查詢參數 API 通常假設以下幾點：

- 查詢參數總是字串
- 它們_大多數_是扁平的
- 使用 `URLSearchParams` 進行序列化和反序列化已經足夠好（劇透警告：其實不夠。）
- 查詢參數的修改與 URL 的路徑緊密耦合，必須一起更新，即使路徑沒有改變。

然而，現實與這些假設大相徑庭。

- 查詢參數代表應用程式狀態，因此不可避免地，我們會期望它們具有與其他狀態管理器相同的開發體驗。這意味著能夠區分基本值型別，並有效地儲存和操作複雜的資料結構，如巢狀陣列和物件。
- 有許多序列化和反序列化狀態的方法，各有不同的權衡。你應該能夠為你的應用程式選擇最佳方法，或者至少得到一個比 `URLSearchParams` 更好的預設值。
- 不可變性與結構共享。每次你字串化和解析 URL 查詢參數時，都會失去引用完整性和物件識別，因為每次新的解析都會創建一個具有唯一記憶體引用的全新資料結構。如果在其生命週期中沒有適當管理，這種持續的序列化和解析可能會導致意外和不良的效能問題，特別是在像 React 這樣選擇透過不可變性追蹤響應性的框架中，或在通常依賴於協調來偵測反序列化資料來源變更的 Solid 中。
- 雖然查詢參數是 URL 的重要組成部分，但它們確實經常獨立於 URL 的路徑而變更。例如，使用者可能想要更改分頁列表的頁碼，而不觸碰 URL 的路徑。

## 查詢參數，「元老級」狀態管理器

你可能在 URL 中看過像 `?page=3` 或 `?filter-name=tanner` 這樣的查詢參數。毫無疑問，這確實是**一種存在於 URL 內的全域狀態形式**。在 URL 中儲存特定的狀態片段很有價值，因為：

- 使用者應該能夠：
  - Cmd/Ctrl + 點擊在新分頁中開啟連結，並可靠地看到他們期望的狀態
  - 將應用程式的連結加入書籤並與他人分享，並確保他們會看到與複製連結時完全相同的狀態。
  - 重新整理你的應用程式或在頁面之間來回瀏覽而不會失去他們的狀態
- 開發者應該能夠輕鬆地：
  - 在 URL 中新增、移除或修改狀態，享有與其他狀態管理器相同的優秀開發體驗
  - 輕鬆驗證來自 URL 的查詢參數，使其格式和型別對應用程式來說是安全可用的
  - 讀取和寫入查詢參數，而無需擔心底層的序列化格式

## JSON 優先的查詢參數

為了實現上述目標，TanStack Router 內建的第一步是一個強大的查詢參數解析器，它會自動將 URL 的查詢字串轉換為結構化的 JSON。這意味著你可以在查詢參數中儲存任何可 JSON 序列化的資料結構，它將被解析並序列化為 JSON。這比 `URLSearchParams` 有很大的改進，後者對類陣列結構和巢狀資料的支援有限。

例如，導航到以下路由：

```tsx
const link = (
  <Link
    to="/shop"
    search={{
      pageIndex: 3,
      includeCategories: ['electronics', 'gifts'],
      sortBy: 'price',
      desc: true,
    }}
  />
)
```

將產生以下 URL：

```
/shop?pageIndex=3&includeCategories=%5B%22electronics%22%2C%22gifts%22%5D&sortBy=price&desc=true
```

當這個 URL 被解析時，查詢參數將被準確地轉換回以下 JSON：

```json
{
  "pageIndex": 3,
  "includeCategories": ["electronics", "gifts"],
  "sortBy": "price",
  "desc": true
}
```

如果你注意到了，這裡有幾件事情正在發生：

- 查詢參數的第一層是扁平的且基於字串，就像 `URLSearchParams` 一樣。
- 第一層不是字串的值會被準確地保留為實際的數字和布林值。
- 巢狀資料結構會自動轉換為 URL 安全的 JSON 字串

> 🧠 其他工具通常假設查詢參數總是扁平且基於字串的，這就是為什麼我們選擇在第一層保持與 URLSearchParam 相容的原因。這最終意味著，即使 TanStack Router 將你的巢狀查詢參數作為 JSON 管理，其他工具仍然能夠正常地寫入 URL 並讀取第一層參數。

## 驗證和型別化查詢參數

儘管 TanStack Router 能夠將查詢參數解析為可靠的 JSON，但它們最終仍然來自**面向使用者的原始文字輸入**。類似於其他序列化邊界，這意味著在你使用查詢參數之前，應該將它們驗證成應用程式可以信任和依賴的格式。

### 引入驗證 + TypeScript！

TanStack Router 提供了方便的 API 來驗證和型別化查詢參數。這一切都從 `Route` 的 `validateSearch` 選項開始：

```tsx
// /routes/shop.products.tsx

type ProductSearchSortOptions = 'newest' | 'oldest' | 'price'

type ProductSearch = {
  page: number
  filter: string
  sort: ProductSearchSortOptions
}

export const Route = createFileRoute('/shop/products')({
  validateSearch: (search: Record<string, unknown>): ProductSearch => {
    // 驗證並解析查詢參數成型別化的狀態
    return {
      page: Number(search?.page ?? 1),
      filter: (search.filter as string) || '',
      sort: (search.sort as ProductSearchSortOptions) || 'newest',
    }
  },
})
```

在上面的範例中，我們正在驗證 `Route` 的查詢參數並回傳一個型別化的 `ProductSearch` 物件。這個型別化的物件隨後會被提供給此路由的其他選項**以及任何子路由！**

### 驗證查詢參數

`validateSearch` 選項是一個函式，它接收 JSON 解析（但未經驗證）的查詢參數作為 `Record<string, unknown>`，並回傳你選擇的型別化物件。通常最好為格式錯誤或意外的查詢參數提供合理的回退值，這樣你的使用者體驗就不會被中斷。

這裡有一個範例：

```tsx
// /routes/shop.products.tsx

type ProductSearchSortOptions = 'newest' | 'oldest' | 'price'

type ProductSearch = {
  page: number
  filter: string
  sort: ProductSearchSortOptions
}

export const Route = createFileRoute('/shop/products')({
  validateSearch: (search: Record<string, unknown>): ProductSearch => {
    // 驗證並解析查詢參數成型別化的狀態
    return {
      page: Number(search?.page ?? 1),
      filter: (search.filter as string) || '',
      sort: (search.sort as ProductSearchSortOptions) || 'newest',
    }
  },
})
```

這裡有一個使用 [Zod](https://zod.dev/) 函式庫的範例（但你可以隨意使用任何你想要的驗證函式庫）來一步驗證和型別化查詢參數：

```tsx
// /routes/shop.products.tsx

import { z } from 'zod'

const productSearchSchema = z.object({
  page: z.number().catch(1),
  filter: z.string().catch(''),
  sort: z.enum(['newest', 'oldest', 'price']).catch('newest'),
})

type ProductSearch = z.infer<typeof productSearchSchema>

export const Route = createFileRoute('/shop/products')({
  validateSearch: (search) => productSearchSchema.parse(search),
})
```

因為 `validateSearch` 也接受具有 `parse` 屬性的物件，這可以縮短為：

```tsx
validateSearch: productSearchSchema
```

在上面的範例中，我們使用了 Zod 的 `.catch()` 修飾符而不是 `.default()` 來避免向使用者顯示錯誤，因為我們堅信如果查詢參數格式錯誤，你可能不想中斷使用者在應用程式中的體驗來顯示一個大大的錯誤訊息。話雖如此，可能有時候你**確實想顯示錯誤訊息**。在這種情況下，你可以使用 `.default()` 而不是 `.catch()`。

其背後的機制依賴於 `validateSearch` 函式拋出錯誤。如果拋出錯誤，路由的 `onError` 選項將被觸發（並且 `error.routerCode` 將被設定為 `VALIDATE_SEARCH`），並且 `errorComponent` 將被渲染而不是路由的 `component`，在那裡你可以按照你喜歡的方式處理查詢參數錯誤。

#### 適配器

當使用像 [Zod](https://zod.dev/) 這樣的函式庫來驗證查詢參數時，你可能想在將查詢參數提交到 URL 之前 `transform` 查詢參數。一個常見的 `zod` `transform` 例如 `default`。

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { z } from 'zod'

const productSearchSchema = z.object({
  page: z.number().default(1),
  filter: z.string().default(''),
  sort: z.enum(['newest', 'oldest', 'price']).default('newest'),
})

export const Route = createFileRoute('/shop/products/')({
  validateSearch: productSearchSchema,
})
```

你可能會驚訝地發現，當你嘗試導航到此路由時，`search` 是必需的。以下 `Link` 會出現型別錯誤，因為缺少 `search`。

```tsx
<Link to="/shop/products" />
```

對於驗證函式庫，我們建議使用適配器，它會推斷正確的 `input` 和 `output` 型別。

### Zod

為 [Zod](https://zod.dev/) 提供了一個適配器，它會傳遞正確的 `input` 型別和 `output` 型別

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { zodValidator } from '@tanstack/zod-adapter'
import { z } from 'zod'

const productSearchSchema = z.object({
  page: z.number().default(1),
  filter: z.string().default(''),
  sort: z.enum(['newest', 'oldest', 'price']).default('newest'),
})

export const Route = createFileRoute('/shop/products/')({
  validateSearch: zodValidator(productSearchSchema),
})
```

這裡的重要部分是以下 `Link` 的使用不再需要 `search` 參數

```tsx
<Link to="/shop/products" />
```

然而，這裡使用 `catch` 會覆蓋型別並使 `page`、`filter` 和 `sort` 變成 `unknown`，導致型別丟失。我們透過提供一個 `fallback` 泛型函式來處理這種情況，它保留型別但在驗證失敗時提供一個 `fallback` 值

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { fallback, zodValidator } from '@tanstack/zod-adapter'
import { z } from 'zod'

const productSearchSchema = z.object({
  page: fallback(z.number(), 1).default(1),
  filter: fallback(z.string(), '').default(''),
  sort: fallback(z.enum(['newest', 'oldest', 'price']), 'newest').default(
    'newest',
  ),
})

export const Route = createFileRoute('/shop/products/')({
  validateSearch: zodValidator(productSearchSchema),
})
```

因此，當導航到此路由時，`search` 是可選的並且保留正確的型別。

雖然不建議，但也可以配置 `input` 和 `output` 型別，以防 `output` 型別比 `input` 型別更準確

```tsx
const productSearchSchema = z.object({
  page: fallback(z.number(), 1).default(1),
  filter: fallback(z.string(), '').default(''),
  sort: fallback(z.enum(['newest', 'oldest', 'price']), 'newest').default(
    'newest',
  ),
})

export const Route = createFileRoute('/shop/products/')({
  validateSearch: zodValidator({
    schema: productSearchSchema,
    input: 'output',
    output: 'input',
  }),
})
```

這提供了靈活性，讓你可以選擇要為導航推斷哪種型別，以及要為讀取查詢參數推斷哪種型別。

### Valibot

> [!WARNING]
> Router 期望安裝 valibot 1.0 套件。

當使用 [Valibot](https://valibot.dev/) 時，不需要適配器來確保正確的 `input` 和 `output` 型別用於導航和讀取查詢參數。這是因為 `valibot` 實作了 [Standard Schema](https://github.com/standard-schema/standard-schema)

```tsx
import { createFileRoute } from '@tanstack/react-router'
import * as v from 'valibot'

const productSearchSchema = v.object({
  page: v.optional(v.fallback(v.number(), 1), 1),
  filter: v.optional(v.fallback(v.string(), ''), ''),
  sort: v.optional(
    v.fallback(v.picklist(['newest', 'oldest', 'price']), 'newest'),
    'newest',
  ),
})

export const Route = createFileRoute('/shop/products/')({
  validateSearch: productSearchSchema,
})
```

### Arktype

> [!WARNING]
> Router 期望安裝 arktype 2.0-rc 套件。

當使用 [ArkType](https://arktype.io/) 時，不需要適配器來確保正確的 `input` 和 `output` 型別用於導航和讀取查詢參數。這是因為 [ArkType](https://arktype.io/) 實作了 [Standard Schema](https://github.com/standard-schema/standard-schema)

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { type } from 'arktype'

const productSearchSchema = type({
  page: 'number = 1',
  filter: 'string = ""',
  sort: '"newest" | "oldest" | "price" = "newest"',
})

export const Route = createFileRoute('/shop/products/')({
  validateSearch: productSearchSchema,
})
```

### Effect/Schema

當使用 [Effect/Schema](https://effect.website/docs/schema/introduction/) 時，不需要適配器來確保正確的 `input` 和 `output` 型別用於導航和讀取查詢參數。這是因為 [Effect/Schema](https://effect.website/docs/schema/standard-schema/) 實作了 [Standard Schema](https://github.com/standard-schema/standard-schema)

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { Schema as S } from 'effect'

const productSearchSchema = S.standardSchemaV1(
  S.Struct({
    page: S.NumberFromString.pipe(
      S.optional,
      S.withDefaults({
        constructor: () => 1,
        decoding: () => 1,
      }),
    ),
    filter: S.String.pipe(
      S.optional,
      S.withDefaults({
        constructor: () => '',
        decoding: () => '',
      }),
    ),
    sort: S.Literal('newest', 'oldest', 'price').pipe(
      S.optional,
      S.withDefaults({
        constructor: () => 'newest' as const,
        decoding: () => 'newest' as const,
      }),
    ),
  }),
)

export const Route = createFileRoute('/shop/products/')({
  validateSearch: productSearchSchema,
})
```

## 讀取查詢參數

一旦你的查詢參數經過驗證和型別化，你終於準備好開始讀取和寫入它們了。在 TanStack Router 中有幾種方法可以做到這一點，讓我們來看看它們。

### 在 Loader 中使用查詢參數

請閱讀 [Loader 中的查詢參數](../data-loading.md#using-loaderdeps-to-access-search-params) 部分，以獲取有關如何使用 `loaderDeps` 選項在 loader 中讀取查詢參數的更多資訊。

### 查詢參數從父路由繼承

父路由的查詢參數和型別會隨著你向下遍歷路由樹而合併，因此子路由也可以存取其父路由的查詢參數：

- `shop.products.tsx`

```tsx
const productSearchSchema = z.object({
  page: z.number().catch(1),
  filter: z.string().catch(''),
  sort: z.enum(['newest', 'oldest', 'price']).catch('newest'),
})

type ProductSearch = z.infer<typeof productSearchSchema>

export const Route = createFileRoute('/shop/products')({
  validateSearch: productSearchSchema,
})
```

- `shop.products.$productId.tsx`

```tsx
export const Route = createFileRoute('/shop/products/$productId')({
  beforeLoad: ({ search }) => {
    search
    // ^? ProductSearch ✅
  },
})
```

### 組件中的查詢參數

你可以透過 `useSearch` hook 在路由的 `component` 中存取路由的已驗證查詢參數。

```tsx
// /routes/shop.products.tsx

export const Route = createFileRoute('/shop/products')({
  validateSearch: productSearchSchema,
})

const ProductList = () => {
  const { page, filter, sort } = Route.useSearch()

  return <div>...</div>
}
```

> [!TIP]
> 如果你的組件是程式碼分割的，你可以使用 [getRouteApi 函式](../code-splitting.md#manually-accessing-route-apis-in-other-files-with-the-getrouteapi-helper) 來避免必須匯入 `Route` 配置以獲得對型別化 `useSearch()` hook 的存取。

### 路由組件之外的查詢參數

你可以使用 `useSearch` hook 在應用程式的任何地方存取路由的已驗證查詢參數。透過傳遞你的起源路由的 `from` id/path，你將獲得更好的型別安全：

```tsx
// /routes/shop.products.tsx
export const Route = createFileRoute('/shop/products')({
  validateSearch: productSearchSchema,
  // ...
})

// 在其他地方...

// /components/product-list-sidebar.tsx
const routeApi = getRouteApi('/shop/products')

const ProductList = () => {
  const routeSearch = routeApi.useSearch()

  // 或者

  const { page, filter, sort } = useSearch({
    from: Route.fullPath,
  })

  return <div>...</div>
}
```

或者，你可以放寬型別安全並透過傳遞 `strict: false` 來獲得一個可選的 `search` 物件：

```tsx
function ProductList() {
  const search = useSearch({
    strict: false,
  })
  // {
  //   page: number | undefined
  //   filter: string | undefined
  //   sort: 'newest' | 'oldest' | 'price' | undefined
  // }

  return <div>...</div>
}
```

## 寫入查詢參數

現在你已經學會了如何讀取路由的查詢參數，你會很高興知道你已經見過主要用於修改和更新它們的 API。讓我們稍微回顧一下

### `<Link search />`

更新查詢參數的最佳方法是使用 `<Link />` 組件上的 `search` prop。

如果要更新當前頁面的查詢並且指定了 `from` prop，則可以省略 `to` prop。
這裡有一個範例：

```tsx
// /routes/shop.products.tsx
export const Route = createFileRoute('/shop/products')({
  validateSearch: productSearchSchema,
})

const ProductList = () => {
  return (
    <div>
      <Link from={Route.fullPath} search={(prev) => ({ page: prev.page + 1 })}>
        下一頁
      </Link>
    </div>
  )
}
```

如果你想在多個路由上渲染的通用組件中更新查詢參數，指定 `from` 可能會很有挑戰性。

在這種情況下，你可以設定 `to="."`，這將讓你存取鬆散型別的查詢參數。
這裡有一個範例來說明這一點：

```tsx
// `page` 是在 __root 路由中定義的查詢參數，因此在所有路由上都可用。
const PageSelector = () => {
  return (
    <div>
      <Link to="." search={(prev) => ({ ...prev, page: prev.page + 1 })}>
        下一頁
      </Link>
    </div>
  )
}
```

如果通用組件僅在路由樹的特定子樹中渲染，你可以使用 `from` 指定該子樹。在這裡，如果你願意，可以省略 `to='.'`。

```tsx
// `page` 是在 /posts 路由中定義的查詢參數，因此在其所有子路由上都可用。
const PageSelector = () => {
  return (
    <div>
      <Link
        from="/posts"
        to="."
        search={(prev) => ({ ...prev, page: prev.page + 1 })}
      >
        下一頁
      </Link>
    </div>
  )
```

### `useNavigate(), navigate({ search })`

`navigate` 函式也接受一個 `search` 選項，其工作方式與 `<Link />` 上的 `search` prop 相同：

```tsx
// /routes/shop.products.tsx
export const Route = createFileRoute('/shop/products/$productId')({
  validateSearch: productSearchSchema,
})

const ProductList = () => {
  const navigate = useNavigate({ from: Route.fullPath })

  return (
    <div>
      <button
        onClick={() => {
          navigate({
            search: (prev) => ({ page: prev.page + 1 }),
          })
        }}
      >
        下一頁
      </button>
    </div>
  )
}
```

### `router.navigate({ search })`

`router.navigate` 函式的工作方式與上面的 `useNavigate`/`navigate` hook/函式完全相同。

### `<Navigate search />`

`<Navigate search />` 組件的工作方式與上面的 `useNavigate`/`navigate` hook/函式完全相同，但接受其選項作為 props 而不是函式參數。

## 使用查詢中介軟體轉換查詢

當建立連結 href 時，預設情況下，查詢字串部分唯一重要的是 `<Link>` 的 `search` 屬性。

TanStack Router 提供了一種在生成 href 之前透過**查詢中介軟體**操作查詢參數的方法。
查詢中介軟體是在為路由或其後代生成新連結時轉換查詢參數的函式。
它們也會在查詢驗證後的導航時執行，以允許操作查詢字串。

以下範例顯示如何確保對於**每個**正在建立的連結，如果 `rootValue` 查詢參數是當前查詢參數的一部分，則會新增它。如果連結在 `search` 中指定了 `rootValue`，那麼該值將用於建立連結。

```tsx
import { z } from 'zod'
import { createFileRoute } from '@tanstack/react-router'
import { zodValidator } from '@tanstack/zod-adapter'

const searchSchema = z.object({
  rootValue: z.string().optional(),
})

export const Route = createRootRoute({
  validateSearch: zodValidator(searchSchema),
  search: {
    middlewares: [
      ({ search, next }) => {
        const result = next(search)
        return {
          rootValue: search.rootValue,
          ...result,
        }
      },
    ],
  },
})
```

由於這個特定的使用案例相當常見，TanStack Router 提供了一個通用實作來透過 `retainSearchParams` 保留查詢參數：

```tsx
import { z } from 'zod'
import { createFileRoute, retainSearchParams } from '@tanstack/react-router'
import { zodValidator } from '@tanstack/zod-adapter'

const searchSchema = z.object({
  rootValue: z.string().optional(),
})

export const Route = createRootRoute({
  validateSearch: zodValidator(searchSchema),
  search: {
    middlewares: [retainSearchParams(['rootValue'])],
  },
})
```

另一個常見的使用案例是，如果設定了預設值，則從連結中去除查詢參數。TanStack Router 透過 `stripSearchParams` 為此使用案例提供了通用實作：

```tsx
import { z } from 'zod'
import { createFileRoute, stripSearchParams } from '@tanstack/react-router'
import { zodValidator } from '@tanstack/zod-adapter'

const defaultValues = {
  one: 'abc',
  two: 'xyz',
}

const searchSchema = z.object({
  one: z.string().default(defaultValues.one),
  two: z.string().default(defaultValues.two),
})

export const Route = createFileRoute('/hello')({
  validateSearch: zodValidator(searchSchema),
  search: {
    // 去除預設值
    middlewares: [stripSearchParams(defaultValues)],
  },
})
```

可以鏈接多個中介軟體。以下範例顯示如何結合 `retainSearchParams` 和 `stripSearchParams`。

```tsx
import {
  Link,
  createFileRoute,
  retainSearchParams,
  stripSearchParams,
} from '@tanstack/react-router'
import { z } from 'zod'
import { zodValidator } from '@tanstack/zod-adapter'

const defaultValues = ['foo', 'bar']

export const Route = createFileRoute('/search')({
  validateSearch: zodValidator(
    z.object({
      retainMe: z.string().optional(),
      arrayWithDefaults: z.string().array().default(defaultValues),
      required: z.string(),
    }),
  ),
  search: {
    middlewares: [
      retainSearchParams(['retainMe']),
      stripSearchParams({ arrayWithDefaults: defaultValues }),
    ],
  },
})
```
