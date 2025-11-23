---
title: 開發者工具
---

> Link，拿著這把劍...我是說開發者工具！...來幫助你的旅程！

舉起你的雙手在空中歡呼，因為 TanStack Router 附帶了專用的開發者工具！🥳

當你開始 TanStack Router 之旅時，你會希望這些開發者工具陪在你身邊。它們有助於視覺化 TanStack Router 的所有內部運作，如果你遇到困難，它們可能會為你節省數小時的除錯時間！

## 安裝

開發者工具是一個需要單獨安裝的套件：

```sh
npm install @tanstack/react-router-devtools
```

或

```sh
pnpm add @tanstack/react-router-devtools
```

或

```sh
yarn add @tanstack/react-router-devtools
```

或

```sh
bun add @tanstack/react-router-devtools
```

## 匯入開發者工具

```js
import { TanStackRouterDevtools } from '@tanstack/react-router-devtools'
```

## 在正式環境中使用開發者工具

如果以 `TanStackRouterDevtools` 匯入，開發者工具在正式環境中不會顯示。如果你想在 `process.env.NODE_ENV === 'production'` 的環境中使用開發者工具，請改用 `TanStackRouterDevtoolsInProd`，它具有所有相同的選項：

```tsx
import { TanStackRouterDevtoolsInProd } from '@tanstack/react-router-devtools'
```

## 在 `RouterProvider` 內使用

讓開發者工具運作的最簡單方法是在根路由（或任何其他路由）中渲染它們。這將自動將開發者工具連接到路由器實例。

```tsx
const rootRoute = createRootRoute({
  component: () => (
    <>
      <Outlet />
      <TanStackRouterDevtools />
    </>
  ),
})

const routeTree = rootRoute.addChildren([
  // ... 其他路由
])

const router = createRouter({
  routeTree,
})

function App() {
  return <RouterProvider router={router} />
}
```

## 手動傳遞路由器實例

如果在 `RouterProvider` 內渲染開發者工具不是你的菜，開發者工具的 `router` prop 接受與你傳遞給 `Router` 元件相同的 `router` 實例。這使得可以將開發者工具放置在頁面上的任何位置，而不僅僅是在 provider 內：

```tsx
function App() {
  return (
    <>
      <RouterProvider router={router} />
      <TanStackRouterDevtools router={router} />
    </>
  )
}
```

## 浮動模式

浮動模式會將開發者工具作為固定的浮動元素掛載在你的應用程式中，並在螢幕角落提供一個切換按鈕來顯示和隱藏開發者工具。這個切換狀態會在重新載入時儲存並記住在 localStorage 中。

將以下程式碼盡可能放在 React 應用程式的高位置。越接近頁面根部，運作效果越好！

```js
import { TanStackRouterDevtools } from '@tanstack/react-router-devtools'

function App() {
  return (
    <>
      <Router />
      <TanStackRouterDevtools initialIsOpen={false} />
    </>
  )
}
```

### 開發者工具選項

- `router: Router`
  - 要連接的路由器實例。
- `initialIsOpen: Boolean`
  - 如果你希望開發者工具預設為開啟狀態，請將此設為 `true`。
- `panelProps: PropsObject`
  - 用於將 props 新增到面板。例如，你可以新增 `className`、`style`（合併和覆蓋預設樣式）等。
- `closeButtonProps: PropsObject`
  - 用於將 props 新增到關閉按鈕。例如，你可以新增 `className`、`style`（合併和覆蓋預設樣式）、`onClick`（擴充預設處理程序）等。
- `toggleButtonProps: PropsObject`
  - 用於將 props 新增到切換按鈕。例如，你可以新增 `className`、`style`（合併和覆蓋預設樣式）、`onClick`（擴充預設處理程序）等。
- `position?: "top-left" | "top-right" | "bottom-left" | "bottom-right"`
  - 預設為 `bottom-left`。
  - TanStack Router 標誌的位置，用於開啟和關閉開發者工具面板。
- `shadowDOMTarget?: ShadowRoot`
  - 為開發者工具指定 Shadow DOM 目標。
  - 預設情況下，開發者工具樣式會套用到主文件（light DOM）的 `<head>` 標籤。當提供 `shadowDOMTarget` 時，樣式將改為套用在此 Shadow DOM 內。
- `containerElement?: string | any`
  - 用於將開發者工具渲染在不同類型的容器元素內，以達到無障礙目的。
  - 允許任何對應到有效內建 JSX 元素的字串。
  - 預設為 'footer'。

## 固定模式

要控制開發者工具的位置，請匯入 `TanStackRouterDevtoolsPanel`：

```js
import { TanStackRouterDevtoolsPanel } from '@tanstack/react-router-devtools'
```

然後可以將其附加到提供的 shadow DOM 目標：

```js
<TanStackRouterDevtoolsPanel
  shadowDOMTarget={shadowContainer}
  router={router}
/>
```

點擊[這裡](https://tanstack.com/router/latest/docs/framework/react/examples/basic-devtools-panel)查看在 StackBlitz 中的實際範例。

## 嵌入模式

嵌入模式會將開發者工具作為應用程式中的一般元件嵌入。之後你可以隨心所欲地為其設定樣式！

```js
import { TanStackRouterDevtoolsPanel } from '@tanstack/react-router-devtools'

function App() {
  return (
    <>
      <Router router={router} />
      <TanStackRouterDevtoolsPanel
        router={router}
        style={styles}
        className={className}
      />
    </>
  )
}
```

### DevtoolsPanel 選項

- `router: Router`
  - 要連接的路由器實例。
- `style: StyleObject`
  - 用於使用內嵌樣式來設定元件樣式的標準 React 樣式物件。
- `className: string`
  - 用於使用類別來設定元件樣式的標準 React className 屬性。
- `isOpen?: boolean`
  - 一個布林變數，指示面板是開啟還是關閉。
- `setIsOpen?: (isOpen: boolean) => void`
  - 一個切換面板開啟和關閉狀態的函式。
- `handleDragStart?: (e: any) => void`
  - 處理開發者工具面板的開啟和關閉。
- `shadowDOMTarget?: ShadowRoot`
  - 為開發者工具指定 Shadow DOM 目標。
  - 預設情況下，開發者工具樣式會套用到主文件（light DOM）的 `<head>` 標籤。當提供 `shadowDOMTarget` 時，樣式將改為套用在此 Shadow DOM 內。
