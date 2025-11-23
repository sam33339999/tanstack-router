---
title: 比較 | TanStack Router & TanStack Start vs Next.js vs React Router / Remix
toc: false
---

正在選擇路由解決方案嗎？這個並排比較突顯了關鍵功能、取捨和常見使用案例，幫助你快速評估每個選項如何符合專案的需求。

雖然我們致力於提供準確且公平的比較，但請注意，此表格可能無法涵蓋每個函式庫的所有細微差別或最新更新。我們建議查閱官方文件並試用每個解決方案，以便為你的特定使用案例做出最明智的決定。

如果你發現任何差異或有改進建議，請不要猶豫，透過本頁底部的「在 GitHub 上編輯此頁」連結貢獻，或在 [TanStack Router GitHub 儲存庫](https://github.com/TanStack/router)中開啟一個 issue。

功能/能力圖示說明：

- ✅ 一流支援、內建功能，無需額外配置或程式碼即可使用
- 🟡 部分支援（以 5 分為滿分）
- 🟠 透過附加元件/社群套件支援
- 🔶 可能實現，但需要自訂程式碼/實作/型別轉換
- 🛑 官方不支援

|                                                | TanStack Router / Start                          | React Router DOM [_(網站)_][router]                | Next.JS [_(網站)_][nextjs]                         |
| ---------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------- | ----------------------------------------------------- |
| Github 儲存庫 / 星星數                            | [![][stars-tanstack-router]][gh-tanstack-router] | [![][stars-router]][gh-router]                        | [![][stars-nextjs]][gh-nextjs]                        |
| 套件大小                                    | [![][bp-tanstack-router]][bpl-tanstack-router]   | [![][bp-router]][bpl-router]                          | ❓                                                    |
| History、Memory 與 Hash 路由器                 | ✅                                               | ✅                                                    | 🛑                                                    |
| 巢狀 / 版面路由                         | ✅                                               | ✅                                                    | 🟡                                                    |
| Suspense 風格的路由轉換                | ✅                                               | ✅                                                    | ✅                                                    |
| 型別安全路由                                | ✅                                               | 🟡 (1/5)                                              | 🟡                                                    |
| 基於程式碼的路由                              | ✅                                               | ✅                                                    | 🛑                                                    |
| 基於檔案的路由                              | ✅                                               | ✅                                                    | ✅                                                    |
| 虛擬/程式化的檔案式路由         | ✅                                               | ✅                                                    | 🛑                                                    |
| 路由載入器                                 | ✅                                               | ✅                                                    | ✅                                                    |
| SWR 載入器快取                             | ✅                                               | 🛑                                                    | ✅                                                    |
| 路由預載                              | ✅                                               | ✅                                                    | ✅                                                    |
| 自動路由預載                         | ✅                                               | ✅                                                    | ✅                                                    |
| 路由預載延遲                        | ✅                                               | 🔶                                                    | 🛑                                                    |
| 路徑參數                                    | ✅                                               | ✅                                                    | ✅                                                    |
| 型別安全的路徑參數                           | ✅                                               | ✅                                                    | 🛑                                                    |
| 型別安全的路由上下文                         | ✅                                               | 🛑                                                    | 🛑                                                    |
| 路徑參數驗證                          | ✅                                               | 🛑                                                    | 🛑                                                    |
| 自訂路徑參數解析/序列化        | ✅                                               | 🛑                                                    | 🛑                                                    |
| 排名路由                                  | ✅                                               | ✅                                                    | ✅                                                    |
| 啟用連結客製化                      | ✅                                               | ✅                                                    | ✅                                                    |
| 樂觀 UI                                  | ✅                                               | ✅                                                    | 🔶                                                    |
| 型別安全的絕對 + 相對導航        | ✅                                               | 🟡 (1/5 透過 `buildHref` 工具)                         | 🟠 (IDE 外掛)                                       |
| 路由掛載/轉換/卸載事件          | ✅                                               | 🛑                                                    | 🛑                                                    |
| 開發者工具                                       | ✅                                               | 🟠                                                    | 🛑                                                    |
| 基本搜尋參數                            | ✅                                               | ✅                                                    | ✅                                                    |
| 搜尋參數 Hooks                             | ✅                                               | ✅                                                    | ✅                                                    |
| `<Link/>`/`useNavigate` 搜尋參數 API       | ✅                                               | 🟡 (僅透過 `to`/`search` 選項支援搜尋字串) | 🟡 (僅透過 `to`/`search` 選項支援搜尋字串) |
| JSON 搜尋參數                             | ✅                                               | 🔶                                                    | 🔶                                                    |
| 型別安全的搜尋參數                         | ✅                                               | 🛑                                                    | 🛑                                                    |
| 搜尋參數結構描述驗證                 | ✅                                               | 🛑                                                    | 🛑                                                    |
| 搜尋參數不可變性 + 結構共享 | ✅                                               | 🔶                                                    | 🛑                                                    |
| 自訂搜尋參數解析/序列化      | ✅                                               | 🔶                                                    | 🛑                                                    |
| 搜尋參數中介軟體                        | ✅                                               | 🛑                                                    | 🛑                                                    |
| Suspense 路由元素                        | ✅                                               | ✅                                                    | ✅                                                    |
| 路由錯誤元素                           | ✅                                               | ✅                                                    | ✅                                                    |
| 路由載入中元素                         | ✅                                               | ✅                                                    | ✅                                                    |
| `<Block>`/`useBlocker`                         | ✅                                               | 🔶 (不支援硬重新載入或跨來源導航)       | 🛑                                                    |
| 延遲原語                            | ✅                                               | ✅                                                    | ✅                                                    |
| 導航捲動復原                  | ✅                                               | ✅                                                    | ❓                                                    |
| 元素捲動復原                      | ✅                                               | 🛑                                                    | 🛑                                                    |
| 非同步捲動復原                       | ✅                                               | 🛑                                                    | 🛑                                                    |
| 路由失效                            | ✅                                               | ✅                                                    | ✅                                                    |
| 執行時路由操作（戰爭迷霧）        | 🛑                                               | ✅                                                    | ✅                                                    |
| 平行路由                                | 🛑                                               | 🛑                                                    | ✅                                                    |
| --                                             | --                                               | --                                                    | --                                                    |
| **全端功能**                                 | --                                               | --                                                    | --                                                    |
| SSR                                            | ✅                                               | ✅                                                    | ✅                                                    |
| 串流式 SSR                                  | ✅                                               | ✅                                                    | ✅                                                    |
| 通用 RPC                                   | ✅                                               | 🛑                                                    | 🛑                                                    |
| 通用 RPC 中介軟體                         | ✅                                               | 🛑                                                    | 🛑                                                    |
| React Server Functions                         | ✅                                               | 🛑                                                    | ✅                                                    |
| React Server Function 中介軟體               | ✅                                               | 🛑                                                    | 🛑                                                    |
| API 路由                                     | ✅                                               | ✅                                                    | ✅                                                    |
| API 中介軟體                                 | ✅                                               | ✅                                                    | ✅                                                    |
| React Server Components                        | 🛑                                               | 🟡 (實驗性)                                     | ✅                                                    |
| `<Form>` API                                   | 🛑                                               | ✅                                                    | ✅                                                    |

[bp-tanstack-router]: https://badgen.net/bundlephobia/minzip/@tanstack/react-router
[bpl-tanstack-router]: https://bundlephobia.com/result?p=@tanstack/react-router
[gh-tanstack-router]: https://github.com/tanstack/router
[stars-tanstack-router]: https://img.shields.io/github/stars/tanstack/router?label=%F0%9F%8C%9F
[_]: _
[router]: https://github.com/remix-run/react-router
[bp-router]: https://badgen.net/bundlephobia/minzip/react-router
[gh-router]: https://github.com/remix-run/react-router
[stars-router]: https://img.shields.io/github/stars/remix-run/react-router?label=%F0%9F%8C%9F
[bpl-router]: https://bundlephobia.com/result?p=react-router
[bpl-history]: https://bundlephobia.com/result?p=history
[_]: _
[nextjs]: https://nextjs.org/docs/routing/introduction
[bp-nextjs]: https://badgen.net/bundlephobia/minzip/next.js?label=All
[gh-nextjs]: https://github.com/vercel/next.js
[stars-nextjs]: https://img.shields.io/github/stars/vercel/next.js?label=%F0%9F%8C%9F
[bpl-nextjs]: https://bundlephobia.com/result?p=next
