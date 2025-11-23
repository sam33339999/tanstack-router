---
id: RouteApiType
title: RouteApi 型別
---

`RouteApi` 描述了一個實例，該實例提供常用 Hook 的型別安全版本，如 `useParams`、`useSearch`、`useRouteContext`、`useNavigate`、`useLoaderData` 和 `useLoaderDeps`，這些 Hook 已預先綁定到特定的路由 ID 和相應的已註冊路由型別。

## `RouteApi` 屬性和方法

`RouteApi` 具有以下屬性和方法：

### `useMatch` 方法

```tsx
  useMatch<TSelected = TAllContext>(opts?: {
    select?: (match: TAllContext) => TSelected
  }): TSelected
```

- [`useMatch`](../useMatchHook.md) Hook 的型別安全版本，已預先綁定到建立 `RouteApi` 實例時使用的路由 ID。
- 選項
  - `opts.select`
    - 可選的
    - `(match: RouteMatch) => TSelected`
    - 如果提供，此函式將使用路由匹配來呼叫，回傳值將從 `useMatch` 返回。此值還將用於使用淺層相等性檢查來確定 Hook 是否應重新渲染其父元件。
  - `opts.structuralSharing`
    - 可選的
    - `boolean`
    - 配置是否為 `select` 返回的值啟用結構共享。
    - 更多資訊請參閱[渲染最佳化指南](../../../guide/render-optimizations.md)。
- 回傳值
  - 如果提供了 `select` 函式，則返回 `select` 函式的回傳值。
  - 如果沒有提供 `select` 函式，則返回 `RouteMatch` 物件，或如果 `opts.strict` 為 `false`，則返回 `RouteMatch` 物件的寬鬆版本。

### `useRouteContext` 方法

```tsx
  useRouteContext<TSelected = TAllContext>(opts?: {
    select?: (search: TAllContext) => TSelected
  }): TSelected
```

- [`useRouteContext`](../useRouteContextHook.md) Hook 的型別安全版本，已預先綁定到建立 `RouteApi` 實例時使用的路由 ID。
- 選項
  - `opts.select`
    - 可選的
    - `(match: RouteContext) => TSelected`
    - 如果提供，此函式將使用路由匹配來呼叫，回傳值將從 `useRouteContext` 返回。此值還將用於使用淺層相等性檢查來確定 Hook 是否應重新渲染其父元件。
- 回傳值
  - 如果提供了 `select` 函式，則返回 `select` 函式的回傳值。
  - 如果沒有提供 `select` 函式，則返回 `RouteContext` 物件，或如果 `opts.strict` 為 `false`，則返回 `RouteContext` 物件的寬鬆版本。

### `useSearch` 方法

```tsx
  useSearch<TSelected = TFullSearchSchema>(opts?: {
    select?: (search: TFullSearchSchema) => TSelected
  }): TSelected
```

- [`useSearch`](../useSearchHook.md) Hook 的型別安全版本，已預先綁定到建立 `RouteApi` 實例時使用的路由 ID。
- 選項
  - `opts.select`
    - 可選的
    - `(match: TFullSearchSchema) => TSelected`
    - 如果提供，此函式將使用路由匹配來呼叫，回傳值將從 `useSearch` 返回。此值還將用於使用淺層相等性檢查來確定 Hook 是否應重新渲染其父元件。
  - `opts.structuralSharing`
    - 可選的
    - `boolean`
    - 配置是否為 `select` 返回的值啟用結構共享。
    - 更多資訊請參閱[渲染最佳化指南](../../../guide/render-optimizations.md)。
- 回傳值
  - 如果提供了 `select` 函式，則返回 `select` 函式的回傳值。
  - 如果沒有提供 `select` 函式，則返回 `TFullSearchSchema` 物件，或如果 `opts.strict` 為 `false`，則返回 `TFullSearchSchema` 物件的寬鬆版本。

### `useParams` 方法

```tsx
  useParams<TSelected = TAllParams>(opts?: {
    select?: (params: TAllParams) => TSelected
  }): TSelected
```

- [`useParams`](../useParamsHook.md) Hook 的型別安全版本，已預先綁定到建立 `RouteApi` 實例時使用的路由 ID。
- 選項
  - `opts.select`
    - 可選的
    - `(match: TAllParams) => TSelected`
    - 如果提供，此函式將使用路由匹配來呼叫，回傳值將從 `useParams` 返回。此值還將用於使用淺層相等性檢查來確定 Hook 是否應重新渲染其父元件。
  - `opts.structuralSharing`
    - 可選的
    - `boolean`
    - 配置是否為 `select` 返回的值啟用結構共享。
    - 更多資訊請參閱[渲染最佳化指南](../../../guide/render-optimizations.md)。
- 回傳值
  - 如果提供了 `select` 函式，則返回 `select` 函式的回傳值。
  - 如果沒有提供 `select` 函式，則返回 `TAllParams` 物件，或如果 `opts.strict` 為 `false`，則返回 `TAllParams` 物件的寬鬆版本。

### `useLoaderData` 方法

```tsx
  useLoaderData<TSelected = TLoaderData>(opts?: {
    select?: (search: TLoaderData) => TSelected
  }): TSelected
```

- [`useLoaderData`](../useLoaderDataHook.md) Hook 的型別安全版本，已預先綁定到建立 `RouteApi` 實例時使用的路由 ID。
- 選項
  - `opts.select`
    - 可選的
    - `(match: TLoaderData) => TSelected`
    - 如果提供，此函式將使用路由匹配來呼叫，回傳值將從 `useLoaderData` 返回。此值還將用於使用淺層相等性檢查來確定 Hook 是否應重新渲染其父元件。
  - `opts.structuralSharing`
    - 可選的
    - `boolean`
    - 配置是否為 `select` 返回的值啟用結構共享。
    - 更多資訊請參閱[渲染最佳化指南](../../../guide/render-optimizations.md)。
- 回傳值
  - 如果提供了 `select` 函式，則返回 `select` 函式的回傳值。
  - 如果沒有提供 `select` 函式，則返回 `TLoaderData` 物件，或如果 `opts.strict` 為 `false`，則返回 `TLoaderData` 物件的寬鬆版本。

### `useLoaderDeps` 方法

```tsx
  useLoaderDeps<TSelected = TLoaderDeps>(opts?: {
    select?: (search: TLoaderDeps) => TSelected
  }): TSelected
```

- [`useLoaderDeps`](../useLoaderDepsHook.md) Hook 的型別安全版本，已預先綁定到建立 `RouteApi` 實例時使用的路由 ID。
- 選項
  - `opts.select`
    - 可選的
    - `(match: TLoaderDeps) => TSelected`
    - 如果提供，此函式將使用路由匹配來呼叫，回傳值將從 `useLoaderDeps` 返回。
  - `opts.structuralSharing`
    - 可選的
    - `boolean`
    - 配置是否為 `select` 返回的值啟用結構共享。
    - 更多資訊請參閱[渲染最佳化指南](../../../guide/render-optimizations.md)。
- 回傳值
  - 如果提供了 `select` 函式，則返回 `select` 函式的回傳值。
  - 如果沒有提供 `select` 函式，則返回 `TLoaderDeps` 物件。

### `useNavigate` 方法

```tsx
  useNavigate(): // 導航函式
```

- [`useNavigate`](../useNavigateHook.md) 的型別安全版本，已預先綁定到建立 `RouteApi` 實例時使用的路由 ID。
