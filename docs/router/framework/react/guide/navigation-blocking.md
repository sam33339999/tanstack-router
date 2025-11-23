---
title: 導航阻擋
---

導航阻擋是一種防止導航發生的方式。這在使用者嘗試導航時很典型，例如當他們：

- 有未儲存的變更
- 正在填寫表單
- 正在進行付款

在這些情況下，應該向使用者顯示提示或自訂 UI，以確認他們是否要離開。

- 如果使用者確認，導航將正常繼續
- 如果使用者取消，所有待處理的導航都將被阻擋

## 導航阻擋如何運作？

導航阻擋會在整個底層歷史記錄 API 上新增一個或多個「阻擋器」層。如果存在任何阻擋器，導航將透過以下方式之一暫停：

- 自訂 UI
  - 如果導航是由我們在路由器層級控制的東西觸發的，我們可以允許你執行任何任務或向使用者顯示任何你想要的 UI 來確認該操作。每個阻擋器的 `blocker` 函式將被非同步且依序執行。如果任何阻擋器函式解析或回傳 `true`，導航將被允許，所有其他阻擋器將繼續執行相同操作，直到所有阻擋器都被允許繼續。如果任何單一阻擋器解析或回傳 `false`，導航將被取消，其餘的 `blocker` 函式將被忽略。
- `onbeforeunload` 事件
  - 對於我們無法直接控制的頁面事件，我們依賴瀏覽器的 `onbeforeunload` 事件。如果使用者嘗試關閉分頁或視窗、重新整理或以任何方式「卸載」頁面資源，瀏覽器的通用「你確定要離開嗎？」對話框將會顯示。如果使用者確認，所有阻擋器將被略過，頁面將卸載。如果使用者取消，卸載將被取消，頁面將保持原樣。

## 如何使用導航阻擋？

有 2 種使用導航阻擋的方式：

- Hook/邏輯式阻擋
- 元件式阻擋

## Hook/邏輯式阻擋

讓我們想像一個場景：我們想在表單有變更時防止導航。我們可以使用 `useBlocker` hook 來達成：

[//]: # 'HookBasedBlockingExample'

```tsx
import { useBlocker } from '@tanstack/react-router'

function MyComponent() {
  const [formIsDirty, setFormIsDirty] = useState(false)

  useBlocker({
    shouldBlockFn: () => {
      if (!formIsDirty) return false

      const shouldLeave = confirm('你確定要離開嗎？')
      return !shouldLeave
    },
  })

  // ...
}
```

[//]: # 'HookBasedBlockingExample'

`shouldBlockFn` 讓你可以型別安全地存取 `current` 和 `next` 位置：

```tsx
import { useBlocker } from '@tanstack/react-router'

function MyComponent() {
  // 始終阻擋從 /foo 到 /bar/123?hello=world 的導航
  const { proceed, reset, status } = useBlocker({
    shouldBlockFn: ({ current, next }) => {
      return (
        current.routeId === '/foo' &&
        next.fullPath === '/bar/$id' &&
        next.params.id === 123 &&
        next.search.hello === 'world'
      )
    },
    withResolver: true,
  })

  // ...
}
```

請注意，即使 `shouldBlockFn` 回傳 `false`，瀏覽器的 `beforeunload` 事件仍可能在頁面重新載入或關閉分頁時被觸發。若要控制這一點，你可以使用 `enableBeforeUnload` 選項來有條件地註冊 `beforeunload` 處理器：

[//]: # 'HookBasedBlockingExample'

```tsx
import { useBlocker } from '@tanstack/react-router'

function MyComponent() {
  const [formIsDirty, setFormIsDirty] = useState(false)

  useBlocker({
    {/* ... */}
    enableBeforeUnload: formIsDirty, // 或 () => formIsDirty
  })

  // ...
}
```

你可以在 [API 參考文件](../../api/router/useBlockerHook.md)中找到更多關於 `useBlocker` hook 的資訊。

## 元件式阻擋

除了邏輯/hook 式阻擋之外，你還可以使用 `Block` 元件來達成類似的結果：

[//]: # 'ComponentBasedBlockingExample'

```tsx
import { Block } from '@tanstack/react-router'

function MyComponent() {
  const [formIsDirty, setFormIsDirty] = useState(false)

  return (
    <Block
      shouldBlockFn={() => {
        if (!formIsDirty) return false

        const shouldLeave = confirm('你確定要離開嗎？')
        return !shouldLeave
      }}
      enableBeforeUnload={formIsDirty}
    />
  )

  // 或

  return (
    <Block
      shouldBlockFn={() => formIsDirty}
      enableBeforeUnload={formIsDirty}
      withResolver
    >
      {({ status, proceed, reset }) => <>{/* ... */}</>}
    </Block>
  )
}
```

[//]: # 'ComponentBasedBlockingExample'

## 如何顯示自訂 UI？

在大多數情況下，在 hook 中使用 `window.confirm` 配合 `shouldBlockFn` 函式和 `withResolver: false` 就足夠了，因為它會清楚地向使用者顯示導航正在被阻擋，並根據他們的回應來解決阻擋。

然而，在某些情況下，你可能想要顯示一個故意較不干擾且更融入你的應用程式設計的自訂 UI。

**注意：** 如果 `withResolver` 為 `true`，`shouldBlockFn` 的回傳值不會解決阻擋。

### Hook/邏輯式自訂 UI 與解析器

[//]: # 'HookBasedCustomUIBlockingWithResolverExample'

```tsx
import { useBlocker } from '@tanstack/react-router'

function MyComponent() {
  const [formIsDirty, setFormIsDirty] = useState(false)

  const { proceed, reset, status } = useBlocker({
    shouldBlockFn: () => formIsDirty,
    withResolver: true,
  })

  // ...

  return (
    <>
      {/* ... */}
      {status === 'blocked' && (
        <div>
          <p>你確定要離開嗎？</p>
          <button onClick={proceed}>是</button>
          <button onClick={reset}>否</button>
        </div>
      )}
    </>
}
```

[//]: # 'HookBasedCustomUIBlockingWithResolverExample'

### Hook/邏輯式自訂 UI 無解析器

[//]: # 'HookBasedCustomUIBlockingWithoutResolverExample'

```tsx
import { useBlocker } from '@tanstack/react-router'

function MyComponent() {
  const [formIsDirty, setFormIsDirty] = useState(false)

  useBlocker({
    shouldBlockFn: () => {
      if (!formIsDirty) {
        return false
      }

      const shouldBlock = new Promise<boolean>((resolve) => {
        // 使用你選擇的模態框管理器
        modals.open({
          title: '你確定要離開嗎？',
          children: (
            <SaveBlocker
              confirm={() => {
                modals.closeAll()
                resolve(false)
              }}
              reject={() => {
                modals.closeAll()
                resolve(true)
              }}
            />
          ),
          onClose: () => resolve(true),
        })
      })
      return shouldBlock
    },
  })

  // ...
}
```

[//]: # 'HookBasedCustomUIBlockingWithoutResolverExample'

### 元件式自訂 UI

與 hook 類似，`Block` 元件回傳相同的狀態和函式作為 render props：

[//]: # 'ComponentBasedCustomUIBlockingExample'

```tsx
import { Block } from '@tanstack/react-router'

function MyComponent() {
  const [formIsDirty, setFormIsDirty] = useState(false)

  return (
    <Block shouldBlockFn={() => formIsDirty} withResolver>
      {({ status, proceed, reset }) => (
        <>
          {/* ... */}
          {status === 'blocked' && (
            <div>
              <p>你確定要離開嗎？</p>
              <button onClick={proceed}>是</button>
              <button onClick={reset}>否</button>
            </div>
          )}
        </>
      )}
    </Block>
  )
}
```

[//]: # 'ComponentBasedCustomUIBlockingExample'
