---
title: 文件 Head 管理
---

文件 head 管理是管理文件的 head、title、meta、link 和 script 標籤的過程，TanStack Router 為使用 Start 的全端應用程式以及使用 `@tanstack/react-router` 的單頁應用程式提供了一種強大的文件 head 管理方式。它提供：

- 自動去重 `title` 和 `meta` 標籤
- 基於路由可見性自動載入/卸載標籤
- 一種可組合的方式來合併來自巢狀路由的 `title` 和 `meta` 標籤

對於使用 Start 的全端應用程式，甚至對於使用 `@tanstack/react-router` 的單頁應用程式，管理文件 head 是任何應用程式的關鍵部分，原因如下：

- SEO
- 社群媒體分享
- 分析
- CSS 和 JS 的載入/卸載

要管理文件 head，你需要渲染 `<HeadContent />` 和 `<Scripts />` 元件，並使用 `routeOptions.head` 屬性來管理路由的 head，該屬性回傳一個包含 `title`、`meta`、`links`、`styles` 和 `scripts` 屬性的物件。

## 管理文件 Head

```tsx
export const Route = createRootRoute({
  head: () => ({
    meta: [
      {
        name: 'description',
        content: 'My App is a web application',
      },
      {
        title: 'My App',
      },
    ],
    links: [
      {
        rel: 'icon',
        href: '/favicon.ico',
      },
    ],
    styles: [
      {
        media: 'all and (max-width: 500px)',
        children: `p {
                  color: blue;
                  background-color: yellow;
                }`,
      },
    ],
    scripts: [
      {
        src: 'https://www.google-analytics.com/analytics.js',
      },
    ],
  }),
})
```

### 去重

預設情況下，TanStack Router 會去重 `title` 和 `meta` 標籤，優先使用在巢狀路由中找到的每個標籤的**最後**一個。

- 在巢狀路由中定義的 `title` 標籤將覆蓋在父路由中定義的 `title` 標籤（但你可以將它們組合在一起，這將在本指南的後續章節中介紹）
- 具有相同 `name` 或 `property` 的 `meta` 標籤將被在巢狀路由中找到的該標籤的最後一個覆蓋

### `<HeadContent />`

`<HeadContent />` 元件是**必需**的，用於渲染文件的 head、title、meta、link 和與 head 相關的 script 標籤。

它應該**在根佈局的 `<head>` 標籤中渲染，或者如果你的應用程式無法管理 `<head>` 標籤，則應盡可能高地在元件樹中渲染**。

### Start/全端應用程式

```tsx
import { HeadContent } from '@tanstack/react-router'

export const Route = createRootRoute({
  component: () => (
    <html>
      <head>
        <HeadContent />
      </head>
      <body>
        <Outlet />
      </body>
    </html>
  ),
})
```

### 單頁應用程式

首先，如果你在 index.html 中設定了 `<title>` 標籤，請將其移除。

```tsx
import { HeadContent } from '@tanstack/react-router'

const rootRoute = createRootRoute({
  component: () => (
    <>
      <HeadContent />
      <Outlet />
    </>
  ),
})
```

## 管理 Body 腳本

除了可以在 `<head>` 標籤中渲染的腳本外，你還可以使用 `routeOptions.scripts` 屬性在 `<body>` 標籤中渲染腳本。這對於載入需要 DOM 載入的腳本（甚至是內嵌腳本）很有用，但在應用程式的主入口點之前（如果你使用 Start 或 TanStack Router 的全端實作，則包括 hydration）。

要做到這一點，你必須：

- 使用 `routeOptions` 物件的 `scripts` 屬性
- [渲染 `<Scripts />` 元件](#scripts)

```tsx
export const Route = createRootRoute({
  scripts: () => [
    {
      children: 'console.log("Hello, world!")',
    },
  ],
})
```

### `<Scripts />`

`<Scripts />` 元件是**必需**的，用於渲染文件的 body 腳本。它應該在根佈局的 `<body>` 標籤中渲染，或者如果你的應用程式無法管理 `<body>` 標籤，則應盡可能高地在元件樹中渲染。

### 範例

```tsx
import { createFileRoute, Scripts } from '@tanstack/react-router'
export const Router = createFileRoute('/')({
  component: () => (
    <html>
      <head />
      <body>
        <Outlet />
        <Scripts />
      </body>
    </html>
  ),
})
```

```tsx
import { Scripts, createRootRoute } from '@tanstack/react-router'

export const Route = createRootRoute({
  component: () => (
    <>
      <Outlet />
      <Scripts />
    </>
  ),
})
```
