---
id: AsyncRouteComponentType
title: AsyncRouteComponent 型別
---

`AsyncRouteComponent` 型別用於描述可以使用 `component.preload()` 方法進行預載入的程式碼分割路由元件。

```tsx
type AsyncRouteComponent<TProps> = SyncRouteComponent<TProps> & {
  preload?: () => Promise<void>
}
```
