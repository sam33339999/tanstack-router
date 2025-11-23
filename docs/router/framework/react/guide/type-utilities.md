---
id: type-utilities
title: 型別工具
---

TanStack Router 公開的大多數型別都是內部的，可能會有破壞性變更，並且不總是易於使用。這就是為什麼 TanStack Router 有一個專注於易用性的公開型別子集，旨在供外部使用。這些型別在型別層級上提供了與 TanStack Router 執行時概念相同的型別安全體驗，並具有提供型別檢查位置的靈活性。

## 使用 `ValidateLinkOptions` 進行連結選項的型別檢查

`ValidateLinkOptions` 對物件字面量型別進行型別檢查，以確保它們在推斷站點符合 `Link` 選項。例如，你可能有一個通用的 `HeadingLink` 元件，它接受 `title` prop 以及 `linkOptions`，這個想法是這個元件可以重複用於任何導航。

```tsx
export interface HeaderLinkProps<
  TRouter extends RegisteredRouter = RegisteredRouter,
  TOptions = unknown,
> {
  title: string
  linkOptions: ValidateLinkOptions<TRouter, TOptions>
}

export function HeadingLink<TRouter extends RegisteredRouter, TOptions>(
  props: HeaderLinkProps<TRouter, TOptions>,
): React.ReactNode
export function HeadingLink(props: HeaderLinkProps): React.ReactNode {
  return (
    <>
      <h1>{props.title}</h1>
      <Link {...props.linkOptions} />
    </>
  )
}
```

使用 `HeadingLink` 的更寬鬆的重載是為了避免你在使用通用簽名時必須進行的型別斷言。使用不帶型別參數的較寬鬆簽名是避免在 `HeadingLink` 實作中進行型別斷言的簡單方法。

所有工具的型別參數都是可選的，但為了獲得最佳 TypeScript 效能，`TRouter` 應該始終為公開的簽名指定。並且 `TOptions` 應該始終在推斷站點（如 `HeadingLink`）使用，以推斷 `linkOptions` 來正確縮小 `params` 和 `search`。

結果是以下內容中的 `linkOptions` 是完全型別安全的

```tsx
<HeadingLink title="Posts" linkOptions={{ to: '/posts' }} />
<HeadingLink title="Post" linkOptions={{ to: '/posts/$postId', params: {postId: 'postId'} }} />
```

## 使用 `ValidateLinkOptionsArray` 進行連結選項陣列的型別檢查

所有導航型別工具都有一個陣列變體。`ValidateLinkOptionsArray` 啟用 `Link` 選項陣列的型別檢查。例如，你可能有一個通用的 `Menu` 元件，其中每個項目都是一個 `Link`。

```tsx
export interface MenuProps<
  TRouter extends RegisteredRouter = RegisteredRouter,
  TItems extends ReadonlyArray<unknown> = ReadonlyArray<unknown>,
> {
  items: ValidateLinkOptionsArray<TRouter, TItems>
}

export function Menu<
  TRouter extends RegisteredRouter = RegisteredRouter,
  TItems extends ReadonlyArray<unknown>,
>(props: MenuProps<TRouter, TItems>): React.ReactNode
export function Menu(props: MenuProps): React.ReactNode {
  return (
    <ul>
      {props.items.map((item) => (
        <li>
          <Link {...item} />
        </li>
      ))}
    </ul>
  )
}
```

這當然允許以下 `items` prop 完全型別安全

```tsx
<Menu
  items={[
    { to: '/posts' },
    { to: '/posts/$postId', params: { postId: 'postId' } },
  ]}
/>
```

也可以為陣列中的每個 `Link` 選項修正 `from`。這將允許所有 `Menu` 項目相對於 `from` 導航。可以透過 `ValidateFromPath` 工具提供 `from` 的額外型別檢查

```tsx
export interface MenuProps<
  TRouter extends RegisteredRouter = RegisteredRouter,
  TItems extends ReadonlyArray<unknown> = ReadonlyArray<unknown>,
  TFrom extends string = string,
> {
  from: ValidateFromPath<TRouter, TFrom>
  items: ValidateLinkOptionsArray<TRouter, TItems, TFrom>
}

export function Menu<
  TRouter extends RegisteredRouter = RegisteredRouter,
  TItems extends ReadonlyArray<unknown>,
  TFrom extends string = string,
>(props: MenuProps<TRouter, TItems, TFrom>): React.ReactNode
export function Menu(props: MenuProps): React.ReactNode {
  return (
    <ul>
      {props.items.map((item) => (
        <li>
          <Link {...item} from={props.from} />
        </li>
      ))}
    </ul>
  )
}
```

`ValidateLinkOptionsArray` 允許你透過提供額外的型別參數來修正 `from`。結果是一個型別安全的 `Link` 選項陣列，提供相對於 `from` 的導航

```tsx
<Menu
  from="/posts"
  items={[{ to: '.' }, { to: './$postId', params: { postId: 'postId' } }]}
/>
```

## 使用 `ValidateRedirectOptions` 進行重新導向選項的型別檢查

`ValidateRedirectOptions` 對物件字面量型別進行型別檢查，以確保它們在推斷站點符合重新導向選項。例如，你可能需要一個通用的 `fetchOrRedirect` 函式，它接受 `url` 以及 `redirectOptions`，這個想法是這個函式在 `fetch` 失敗時會重新導向。

```tsx
export async function fetchOrRedirect<
  TRouter extends RegisteredRouter = RegisteredRouter,
  TOptions,
>(
  url: string,
  redirectOptions: ValidateRedirectOptions<TRouter, TOptions>,
): Promise<unknown>
export async function fetchOrRedirect(
  url: string,
  redirectOptions: ValidateRedirectOptions,
): Promise<unknown> {
  const response = await fetch(url)

  if (!response.ok && response.status === 401) {
    throw redirect(redirectOptions)
  }

  return await response.json()
}
```

結果是傳遞給 `fetchOrRedirect` 的 `redirectOptions` 是完全型別安全的

```tsx
fetchOrRedirect('http://example.com/', { to: '/login' })
```

## 使用 `ValidateNavigateOptions` 進行導航選項的型別檢查

`ValidateNavigateOptions` 對物件字面量型別進行型別檢查，以確保它們在推斷站點符合導航選項。例如，你可能想要編寫一個自訂 hook 來啟用/停用導航。

[//]: # 'TypeCheckingNavigateOptionsWithValidateNavigateOptionsImpl'

```tsx
export interface UseConditionalNavigateResult {
  enable: () => void
  disable: () => void
  navigate: () => void
}

export function useConditionalNavigate<
  TRouter extends RegisteredRouter = RegisteredRouter,
  TOptions,
>(
  navigateOptions: ValidateNavigateOptions<TRouter, TOptions>,
): UseConditionalNavigateResult
export function useConditionalNavigate(
  navigateOptions: ValidateNavigateOptions,
): UseConditionalNavigateResult {
  const [enabled, setEnabled] = useState(false)
  const navigate = useNavigate()
  return {
    enable: () => setEnabled(true),
    disable: () => setEnabled(false),
    navigate: () => {
      if (enabled) {
        navigate(navigateOptions)
      }
    },
  }
}
```

[//]: # 'TypeCheckingNavigateOptionsWithValidateNavigateOptionsImpl'

結果是傳遞給 `useConditionalNavigate` 的 `navigateOptions` 是完全型別安全的，我們可以基於 react 狀態啟用/停用導航

```tsx
const { enable, disable, navigate } = useConditionalNavigate({
  to: '/posts/$postId',
  params: { postId: 'postId' },
})
```
