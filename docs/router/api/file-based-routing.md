---
title: 檔案式路由 API 參考
---

TanStack Router 的檔案式路由非常靈活，可以根據您的專案需求進行配置。

## 配置選項

以下是可用於配置檔案式路由的選項：

- [`routesDirectory`（必填）](#routesdirectory-required)
- [`generatedRouteTree`（必填）](#generatedroutetree-required)
- [`virtualRouteConfig`](#virtualrouteconfig)
- [`routeFilePrefix`](#routefileprefix)
- [`routeFileIgnorePrefix`](#routefileignoreprefix)
- [`routeFileIgnorePattern`](#routefileignorepattern)
- [`indexToken`](#indextoken)
- [`routeToken`](#routetoken)
- [`quoteStyle`](#quotestyle)
- [`semicolons`](#semicolons)
- [`autoCodeSplitting`](#autocodesplitting)
- [`disableTypes`](#disabletypes)
- [`addExtensions`](#addextensions)
- [`disableLogging`](#disablelogging)
- [`routeTreeFileHeader`](#routetreefileheader)
- [`routeTreeFileFooter`](#routetreefilefooter)
- [`enableRouteTreeFormatting`](#enableroutetreeformatting)
- [`tmpDir`](#tmpdir)

> [!WARNING]
> 請勿將 `routeFilePrefix`、`routeFileIgnorePrefix` 或 `routeFileIgnorePattern` 選項設定為與**檔案命名慣例**指南中使用的任何標記相符，否則可能會遇到意外行為。

### `routesDirectory`（必填）

這是路由檔案所在目錄的路徑，相對於 cwd（當前工作目錄）。

預設情況下，該值設定為以下內容，且不能設定為空 `string` 或 `undefined`。

```txt
./src/routes
```

### `generatedRouteTree`（必填）

這是生成的路由樹將被儲存的檔案路徑，相對於 cwd（當前工作目錄）。

預設情況下，該值設定為以下內容，且不能設定為空 `string` 或 `undefined`。

```txt
./src/routeTree.gen.ts
```

如果 [`disableTypes`](#disabletypes) 設定為 `true`，生成的路由樹將以 `.js` 副檔名而非 `.ts` 儲存。

### `virtualRouteConfig`

此選項用於配置虛擬檔案路由功能。有關更多資訊，請參閱「虛擬檔案路由」指南。

預設情況下，此值設定為 `undefined`。

### `routeFilePrefix`

此選項用於識別路由目錄中的路由檔案。這意味著只有以此前綴開頭的檔案才會被視為路由。

預設情況下，此值設定為 ``，因此路由目錄中的所有檔案都將被視為路由。

### `routeFileIgnorePrefix`

此選項用於忽略路由目錄中的特定檔案和目錄。如果您想要「選擇性加入」某些不希望被視為路由的檔案或目錄，這會很有用。

預設情況下，此值設定為 `-`。

使用此選項時，您可以擁有如下結構，讓您能夠共置不是路由檔案的相關檔案：

```txt
src/routes
├── posts
│   ├── -components  // 被忽略
│   │   ├── Post.tsx
│   ├── index.tsx
│   ├── route.tsx
```

### `routeFileIgnorePattern`

此選項用於忽略路由目錄中的特定檔案和目錄。它可以使用正規表達式格式。例如，`.((css|const).ts)|test-page` 將忽略名稱包含 `.css.ts`、`.const.ts` 或 `test-page` 的檔案/目錄。

預設情況下，此值設定為 `undefined`。

### `routeToken`

如路由概念指南中所述，佈局路由會在指定路徑處渲染，而子路由則在佈局路由內渲染。`routeToken` 用於識別路由目錄中的佈局路由檔案。

預設情況下，此值設定為 `route`。

> 🧠 以下檔案名稱在執行時期會對應到相同的 URL：

```txt
src/routes/posts.tsx -> /posts
src/routes/posts.route.tsx -> /posts
src/routes/posts/route.tsx -> /posts
```

### `indexToken`

如路由概念指南中所述，索引路由是指當 URL 路徑與父路由完全相同時所匹配的路由。`indexToken` 用於識別路由目錄中的索引路由檔案。

預設情況下，此值設定為 `index`。

> 🧠 以下檔案名稱在執行時期會對應到相同的 URL：

```txt
src/routes/posts.index.tsx -> /posts/
src/routes/posts/index.tsx -> /posts/
```

### `quoteStyle`

當生成路由樹以及首次建立新路由時，這些檔案將使用您在此處指定的引號樣式進行格式化。

預設情況下，此值設定為 `single`。

> [!TIP]
> 您應該從 linter 和格式化工具中忽略生成的路由樹檔案路徑，以避免衝突。

### `semicolons`

當生成路由樹以及首次建立新路由時，如果此選項設定為 `true`，這些檔案將使用分號進行格式化。

預設情況下，此值設定為 `false`。

> [!TIP]
> 您應該從 linter 和格式化工具中忽略生成的路由樹檔案路徑，以避免衝突。

### `autoCodeSplitting`

此功能僅在您使用 TanStack Router Bundler 外掛程式時可用。

此選項用於為非關鍵路由配置項目啟用自動程式碼分割。有關更多資訊，請參閱「自動程式碼分割」指南。

預設情況下，此值設定為 `false`。

> [!IMPORTANT]
> TanStack Router 的下一個主要版本（即 v2）將預設將此值設定為 `true`。

### `disableTypes`

此選項用於停用為路由樹生成型別。

如果設定為 `true`，生成的路由樹將不包含任何型別，並將以 `.js` 檔案而非 `.ts` 檔案的形式寫入。

預設情況下，此值設定為 `false`。

### `addExtensions`

此選項會將副檔名新增到生成的路由樹中的路由名稱。

預設情況下，此值設定為 `false`。

### `disableLogging`

此選項會關閉路由生成過程的控制台記錄。

預設情況下，此值設定為 `false`。

### `routeTreeFileHeader`

此選項允許您在生成的路由樹檔案開頭預先附加內容。

預設情況下，此值設定為：

```json
[
  "/* eslint-disable */",
  "// @ts-nocheck",
  "// noinspection JSUnusedGlobalSymbols"
]
```

### `routeTreeFileFooter`

此選項允許您在生成的路由樹檔案末尾附加內容。

預設情況下，此值設定為：

```json
[]
```

### `enableRouteTreeFormatting`

此選項會為生成的路由樹檔案啟用格式化功能，對於大型專案來說這可能很耗時。

預設情況下，此值設定為 `true`。

### `tmpDir`

原子檔案寫入（路由檔案和生成的路由樹檔案）的實作方式是先建立一個臨時檔案，然後將其重新命名到實際位置。

此配置選項允許配置用於建立這些臨時檔案的臨時目錄路徑。
如果是相對路徑，它將相對於當前工作目錄解析。
如果未設定此值，將使用 `process.env.TSR_TMP_DIR`。
如果 `process.env.TSR_TMP_DIR` 未設定，則預設為相對於當前工作目錄的 `.tanstack/tmp`。
