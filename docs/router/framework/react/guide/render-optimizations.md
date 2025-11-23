---
title: 渲染優化
---

TanStack Router 包含多種優化，以確保你的元件只在必要時重新渲染。這些優化包括：

## 結構共享

TanStack Router 使用一種稱為「結構共享」的技術來在重新渲染之間盡可能多地保留參考，這對於儲存在 URL 中的狀態特別有用，例如搜尋參數。

例如，考慮一個具有兩個搜尋參數 `foo` 和 `bar` 的 `details` 路由，像這樣存取：

```tsx
const search = Route.useSearch()
```

當從 `/details?foo=f1&bar=b1` 導航到 `/details?foo=f1&bar=b2` 時只更改 `bar`，`search.foo` 將保持參考穩定，只有 `search.bar` 會被替換。

## 精細選擇器

你可以使用各種 hooks（如 `useRouterState`、`useSearch` 等）來存取和訂閱路由器狀態。如果你只希望特定元件在路由器狀態的特定子集（例如搜尋參數的子集）更改時重新渲染，你可以使用 `select` 屬性進行部分訂閱。

```tsx
// 當 `bar` 更改時，元件不會重新渲染
const foo = Route.useSearch({ select: ({ foo }) => foo })
```

### 精細選擇器的結構共享

`select` 函式可以對路由器狀態執行各種計算，允許你回傳不同類型的值，例如物件。例如：

```tsx
const result = Route.useSearch({
  select: (search) => {
    return {
      foo: search.foo,
      hello: `hello ${search.foo}`,
    }
  },
})
```

雖然這可以運作，但它會導致你的元件每次都重新渲染，因為 `select` 現在每次被呼叫時都會回傳一個新物件。

你可以透過使用上面描述的「結構共享」來避免這個重新渲染問題。預設情況下，結構共享是關閉的以保持向後相容性，但這可能會在 v2 中更改。

要為精細選擇器啟用結構共享，你有兩個選項：

#### 在路由器選項中預設啟用它：

```tsx
const router = createRouter({
  routeTree,
  defaultStructuralSharing: true,
})
```

#### 在每個 hook 使用時啟用它，如下所示：

```tsx
const result = Route.useSearch({
  select: (search) => {
    return {
      foo: search.foo,
      hello: `hello ${search.foo}`,
    }
  },
  structuralSharing: true,
})
```

> [!IMPORTANT]
> 結構共享僅適用於 JSON 相容的資料。這意味著如果啟用了結構共享，你不能使用 `select` 來回傳像類別實例這樣的項目。

根據 TanStack Router 的型別安全設計，如果你嘗試以下操作，TypeScript 將引發錯誤：

```tsx
const result = Route.useSearch({
  select: (search) => {
    return {
      date: new Date(),
    }
  },
  structuralSharing: true,
})
```

如果在路由器選項中預設啟用了結構共享，你可以透過設定 `structuralSharing: false` 來防止此錯誤。
