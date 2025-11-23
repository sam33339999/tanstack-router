---
title: 自訂搜尋參數序列化
---

預設情況下，TanStack Router 使用 `JSON.stringify` 和 `JSON.parse` 自動解析和序列化你的 URL 搜尋參數。此過程涉及對搜尋字串進行轉義和還原轉義，這是 URL 搜尋參數的常見做法，此外還有搜尋物件的序列化和反序列化。

例如，使用預設配置，如果你有以下搜尋物件：

```tsx
const search = {
  page: 1,
  sort: 'asc',
  filters: { author: 'tanner', min_words: 800 },
}
```

它將被序列化並轉義為以下搜尋字串：

```txt
?page=1&sort=asc&filters=%7B%22author%22%3A%22tanner%22%2C%22min_words%22%3A800%7D
```

我們可以用以下程式碼實作預設行為：

```tsx
import {
  createRouter,
  parseSearchWith,
  stringifySearchWith,
} from '@tanstack/react-router'

const router = createRouter({
  // ...
  parseSearch: parseSearchWith(JSON.parse),
  stringifySearch: stringifySearchWith(JSON.stringify),
})
```

然而，這種預設行為可能不適合所有用例。例如，你可能想要使用不同的序列化格式，例如 base64 編碼，或者你可能想要使用專門的序列化/反序列化函式庫，例如 [query-string](https://github.com/sindresorhus/query-string)、[JSURL2](https://github.com/wmertens/jsurl2) 或 [Zipson](https://jgranstrom.github.io/zipson/)。

這可以透過在 [`Router`](../../api/router/RouterOptionsType.md#stringifysearch-method) 配置中為 `parseSearch` 和 `stringifySearch` 選項提供你自己的序列化和反序列化函式來實現。執行此操作時，你可以利用 TanStack Router 的內建輔助函式 `parseSearchWith` 和 `stringifySearchWith` 來簡化過程。

> [!TIP]
> 序列化和反序列化的一個重要方面是，你能夠在反序列化後取回相同的物件。這很重要，因為如果序列化和反序列化過程沒有正確完成，你可能會遺失一些資訊。例如，如果你使用的函式庫不支援巢狀物件，你在反序列化搜尋字串時可能會遺失巢狀物件。

![顯示 URL 搜尋參數序列化和反序列化冪等性質的圖表](https://raw.githubusercontent.com/TanStack/router/main/docs/router/assets/search-serialization-deserialization-idempotency.jpg)

以下是一些如何在 TanStack Router 中自訂搜尋參數序列化的範例：

## 使用 Base64

通常會對你的搜尋參數進行 base64 編碼，以在瀏覽器和 URL 展開工具等之間實現最大相容性。這可以用以下程式碼完成：

```tsx
import {
  Router,
  parseSearchWith,
  stringifySearchWith,
} from '@tanstack/react-router'

const router = createRouter({
  parseSearch: parseSearchWith((value) => JSON.parse(decodeFromBinary(value))),
  stringifySearch: stringifySearchWith((value) =>
    encodeToBinary(JSON.stringify(value)),
  ),
})

function decodeFromBinary(str: string): string {
  return decodeURIComponent(
    Array.prototype.map
      .call(atob(str), function (c) {
        return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2)
      })
      .join(''),
  )
}

function encodeToBinary(str: string): string {
  return btoa(
    encodeURIComponent(str).replace(/%([0-9A-F]{2})/g, function (match, p1) {
      return String.fromCharCode(parseInt(p1, 16))
    }),
  )
}
```

> [⚠️ 為什麼此程式碼片段不使用 atob/btoa？](#safe-binary-encodingdecoding)

因此，如果我們使用此配置將前面的物件轉換為搜尋字串，它會像這樣：

```txt
?page=1&sort=asc&filters=eyJhdXRob3IiOiJ0YW5uZXIiLCJtaW5fd29yZHMiOjgwMH0%3D
```

> [!WARNING]
> 如果你將使用者輸入序列化為 Base64，你可能會導致與 URL 反序列化發生衝突。這可能導致意外行為，例如 URL 無法正確解析或被解釋為不同的值。為了避免這種情況，你應該使用安全的二進位編碼/解碼方法對搜尋參數進行編碼（見下文）。

## 使用 query-string 函式庫

[query-string](https://github.com/sindresorhus/query-string) 函式庫因能夠可靠地解析和字串化查詢字串而很受歡迎。你可以使用它來自訂搜尋參數的序列化格式。這可以用以下程式碼完成：

```tsx
import { createRouter } from '@tanstack/react-router'
import qs from 'query-string'

const router = createRouter({
  // ...
  stringifySearch: stringifySearchWith((value) =>
    qs.stringify(value, {
      // ...options
    }),
  ),
  parseSearch: parseSearchWith((value) =>
    qs.parse(value, {
      // ...options
    }),
  ),
})
```

因此，如果我們使用此配置將前面的物件轉換為搜尋字串，它會像這樣：

```txt
?page=1&sort=asc&filters=author%3Dtanner%26min_words%3D800
```

## 使用 JSURL2 函式庫

[JSURL2](https://github.com/wmertens/jsurl2) 是一個非標準函式庫，可以壓縮 URL 同時仍然保持可讀性。這可以用以下程式碼完成：

```tsx
import {
  Router,
  parseSearchWith,
  stringifySearchWith,
} from '@tanstack/react-router'
import { parse, stringify } from 'jsurl2'

const router = createRouter({
  // ...
  parseSearch: parseSearchWith(parse),
  stringifySearch: stringifySearchWith(stringify),
})
```

因此，如果我們使用此配置將前面的物件轉換為搜尋字串，它會像這樣：

```txt
?page=1&sort=asc&filters=(author~tanner~min*_words~800)~
```

## 使用 Zipson 函式庫

[Zipson](https://jgranstrom.github.io/zipson/) 是一個非常使用者友善且效能優異的 JSON 壓縮函式庫（在執行效能和產生的壓縮效能方面都是如此）。要用它壓縮你的搜尋參數（這需要對它們進行轉義/還原轉義以及 base64 編碼/解碼），你可以使用以下程式碼：

```tsx
import {
  Router,
  parseSearchWith,
  stringifySearchWith,
} from '@tanstack/react-router'
import { stringify, parse } from 'zipson'

const router = createRouter({
  parseSearch: parseSearchWith((value) => parse(decodeFromBinary(value))),
  stringifySearch: stringifySearchWith((value) =>
    encodeToBinary(stringify(value)),
  ),
})

function decodeFromBinary(str: string): string {
  return decodeURIComponent(
    Array.prototype.map
      .call(atob(str), function (c) {
        return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2)
      })
      .join(''),
  )
}

function encodeToBinary(str: string): string {
  return btoa(
    encodeURIComponent(str).replace(/%([0-9A-F]{2})/g, function (match, p1) {
      return String.fromCharCode(parseInt(p1, 16))
    }),
  )
}
```

> [⚠️ 為什麼此程式碼片段不使用 atob/btoa？](#safe-binary-encodingdecoding)

因此，如果我們使用此配置將前面的物件轉換為搜尋字串，它會像這樣：

```txt
?page=1&sort=asc&filters=JTdCJUMyJUE4YXV0aG9yJUMyJUE4JUMyJUE4dGFubmVyJUMyJUE4JUMyJUE4bWluX3dvcmRzJUMyJUE4JUMyJUEyQ3UlN0Q%3D
```

<hr>

### 安全的二進位編碼/解碼

在瀏覽器中，`atob` 和 `btoa` 函式不能保證對非 UTF8 字元正常運作。我們建議使用這些編碼/解碼工具：

要從字串編碼為二進位字串：

```typescript
export function encodeToBinary(str: string): string {
  return btoa(
    encodeURIComponent(str).replace(/%([0-9A-F]{2})/g, function (match, p1) {
      return String.fromCharCode(parseInt(p1, 16))
    }),
  )
}
```

要從二進位字串解碼為字串：

```typescript
export function decodeFromBinary(str: string): string {
  return decodeURIComponent(
    Array.prototype.map
      .call(atob(str), function (c) {
        return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2)
      })
      .join(''),
  )
}
```
