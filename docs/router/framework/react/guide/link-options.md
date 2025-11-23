---
title: 連結選項
---

你可能想要重複使用打算傳遞給 `Link`、`redirect` 或 `navigate` 的選項。在這種情況下，你可能會決定使用物件字面量是表示傳遞給 `Link` 的選項的好方法。

```tsx
const dashboardLinkOptions = {
  to: '/dashboard',
  search: { search: '' },
}

function DashboardComponent() {
  return <Link {...dashboardLinkOptions} />
}
```

這裡有幾個問題。`dashboardLinkOptions.to` 被推斷為 `string`，預設情況下，當傳遞給 `Link`、`navigate` 或 `redirect` 時，它將解析為每個路由（這個特定問題可以透過 `as const` 來修復）。這裡的另一個問題是，我們不知道 `dashboardLinkOptions` 是否通過型別檢查器，直到它被展開到 `Link` 中。我們可以很容易地建立不正確的導航選項，只有當選項被展開到 `Link` 中時，我們才知道有型別錯誤。

### 使用 `linkOptions` 函式建立可重複使用的選項

`linkOptions` 是一個函式，它對物件字面量進行型別檢查，並按原樣回傳推斷的輸入。這在使用之前對選項提供了與 `Link` 完全相同的型別安全性，從而更容易維護和重複使用。我們上面使用 `linkOptions` 的範例看起來像這樣：

```tsx
const dashboardLinkOptions = linkOptions({
  to: '/dashboard',
  search: { search: '' },
})

function DashboardComponent() {
  return <Link {...dashboardLinkOptions} />
}
```

這允許對 `dashboardLinkOptions` 進行急切的型別檢查，然後可以在任何地方重複使用

```tsx
const dashboardLinkOptions = linkOptions({
  to: '/dashboard',
  search: { search: '' },
})

export const Route = createFileRoute('/dashboard')({
  component: DashboardComponent,
  validateSearch: (input) => ({ search: input.search }),
  beforeLoad: () => {
    // 可以在 redirect 中使用
    throw redirect(dashboardLinkOptions)
  },
})

function DashboardComponent() {
  const navigate = useNavigate()

  return (
    <div>
      {/** 可以在 navigate 中使用 */}
      <button onClick={() => navigate(dashboardLinkOptions)} />

      {/** 可以在 Link 中使用 */}
      <Link {...dashboardLinkOptions} />
    </div>
  )
}
```

### `linkOptions` 陣列

在建立導航時，你可能會循環遍歷一個陣列來構建導航欄。在這種情況下，`linkOptions` 可以用於對打算用於 `Link` props 的物件字面量陣列進行型別檢查

```tsx
const options = linkOptions([
  {
    to: '/dashboard',
    label: 'Summary',
    activeOptions: { exact: true },
  },
  {
    to: '/dashboard/invoices',
    label: 'Invoices',
  },
  {
    to: '/dashboard/users',
    label: 'Users',
  },
])

function DashboardComponent() {
  return (
    <>
      <div className="flex items-center border-b">
        <h2 className="text-xl p-2">Dashboard</h2>
      </div>

      <div className="flex flex-wrap divide-x">
        {options.map((option) => {
          return (
            <Link
              {...option}
              key={option.to}
              activeProps={{ className: `font-bold` }}
              className="p-2"
            >
              {option.label}
            </Link>
          )
        })}
      </div>
      <hr />

      <Outlet />
    </>
  )
}
```

`linkOptions` 的輸入被推斷並回傳，如使用 `label` 所示，這在 `Link` props 上不存在
