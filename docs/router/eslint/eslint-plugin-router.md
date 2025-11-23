---
id: eslint-plugin-router
title: ESLint 路由插件
---

TanStack Router 附帶了自己的 ESLint 插件。此插件用於強制執行最佳實踐，並幫助您避免常見錯誤。

## 安裝

此插件是一個獨立的套件，您需要安裝它：

```sh
npm install -D @tanstack/eslint-plugin-router
```

或

```sh
pnpm add -D @tanstack/eslint-plugin-router
```

或

```sh
yarn add -D @tanstack/eslint-plugin-router
```

或

```sh
bun add -D @tanstack/eslint-plugin-router
```

## 扁平設定檔（`eslint.config.js`）

ESLint 9.0 的發布引入了一種使用扁平設定檔格式來設定 ESLint 的新方法。這種新格式更加靈活，允許您以比舊版 `.eslintrc` 格式更精細的方式設定 ESLint。TanStack Router ESLint 插件支援這種新格式，並提供一個推薦的設定檔，您可以使用它來啟用插件的所有推薦規則。

### 推薦的扁平設定檔設置

要啟用我們插件的所有推薦規則，請新增以下設定：

```js
// eslint.config.js
import pluginRouter from '@tanstack/eslint-plugin-router'

export default [
  ...pluginRouter.configs['flat/recommended'],
  // 其他設定...
]
```

### 自訂扁平設定檔設置

或者，您可以載入插件並僅設定您想要使用的規則：

```js
// eslint.config.js
import pluginRouter from '@tanstack/eslint-plugin-router'

export default [
  {
    plugins: {
      '@tanstack/router': pluginRouter,
    },
    rules: {
      '@tanstack/router/create-route-property-order': 'error',
    },
  },
  // 其他設定...
]
```

## 舊版設定檔（`.eslintrc`）

在 ESLint 9.0 發布之前，設定 ESLint 的最常見方式是使用 `.eslintrc` 檔案。TanStack Router ESLint 插件仍然支援此設定方法。

### 推薦的舊版設定檔設置

要啟用我們插件的所有推薦規則，請在 extends 中新增 `plugin:@tanstack/eslint-plugin-router/recommended`：

```json
{
  "extends": ["plugin:@tanstack/eslint-plugin-router/recommended"]
}
```

### 自訂舊版設定檔設置

或者，將 `@tanstack/eslint-plugin-router` 新增到 plugins 區段，並設定您想要使用的規則：

```json
{
  "plugins": ["@tanstack/eslint-plugin-router"],
  "rules": {
    "@tanstack/router/create-route-property-order": "error"
  }
}
```

## 規則

TanStack Router ESLint 插件提供以下規則：

- [@tanstack/router/create-route-property-order](../create-route-property-order.md)

## 與其他 ESLint 插件的衝突

如果您已安裝其他 ESLint 插件，它們可能有與此插件衝突的規則。如果是這樣，您需要進行一些調整以允許這些插件協同運作。

### `typescript-eslint`

[`@typescript-eslint/only-throw-error`](https://typescript-eslint.io/rules/only-throw-error/) 規則在 `recommended-type-checked` 和 `strict-type-checked` 規則集中預設啟用，不允許拋出非 Error 值作為例外，這被認為是一種良好的實踐。

為了確保它不會與 TanStack Router 發生衝突，您應該將 `redirect` 新增到允許拋出的物件中。

```json
{
  "rules": {
    "@typescript-eslint/only-throw-error": [
      "error",
      {
        "allow": [
          {
            "from": "package",
            "package": "@tanstack/router-core",
            "name": "Redirect"
          }
        ]
      }
    ]
  }
}
```
