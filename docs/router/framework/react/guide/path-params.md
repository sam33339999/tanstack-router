---
title: 路徑參數
---

路徑參數用於匹配單一區段（直到下一個 `/` 之前的文字），並將其值以 **具名** 變數的形式回傳給你。它們透過在路徑中使用 `$` 字元前綴來定義，後面接著要指派給它的鍵變數。以下是有效的路徑參數路徑：

- `$postId`
- `$name`
- `$teamId`
- `about/$name`
- `team/$teamId`
- `blog/$postId`

由於路徑參數路由只會匹配到下一個 `/`，因此可以建立子路由以繼續表達階層結構：

讓我們建立一個使用路徑參數來匹配文章 ID 的文章路由檔案：

- `posts.$postId.tsx`

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params }) => {
    return fetchPost(params.postId)
  },
})
```

## 子路由可以使用路徑參數

一旦路徑參數被解析，它就可以供所有子路由使用。這意味著如果我們為 `postRoute` 定義一個子路由，我們可以在子路由的路徑中使用 URL 中的 `postId` 變數！

## 載入器中的路徑參數

路徑參數會以 `params` 物件的形式傳遞給載入器。此物件的鍵是路徑參數的名稱，而值是從實際 URL 路徑中解析出來的值。例如，如果我們訪問 `/blog/123` URL，`params` 物件將是 `{ postId: '123' }`：

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params }) => {
    return fetchPost(params.postId)
  },
})
```

`params` 物件也會傳遞給 `beforeLoad` 選項：

```tsx
export const Route = createFileRoute('/posts/$postId')({
  beforeLoad: async ({ params }) => {
    // 對 params.postId 做一些處理
  },
})
```

## 元件中的路徑參數

如果我們在 `postRoute` 中加入一個元件，我們可以透過路由的 `useParams` hook 來存取 URL 中的 `postId` 變數：

```tsx
export const Route = createFileRoute('/posts/$postId')({
  component: PostComponent,
})

function PostComponent() {
  const { postId } = Route.useParams()
  return <div>Post {postId}</div>
}
```

> 🧠 快速提示：如果你的元件是程式碼分割的，你可以使用 [getRouteApi 函式](../code-splitting.md#manually-accessing-route-apis-in-other-files-with-the-getrouteapi-helper)，以避免需要匯入 `Route` 設定來存取具型別的 `useParams()` hook。

## 路由外的路徑參數

你也可以使用全域匯出的 `useParams` hook，從應用程式中的任何元件存取任何已解析的路徑參數。你需要將 `strict: false` 選項傳遞給 `useParams`，表示你想從一個不明確的位置存取參數：

```tsx
function PostComponent() {
  const { postId } = useParams({ strict: false })
  return <div>Post {postId}</div>
}
```

## 使用路徑參數進行導航

當導航到具有路徑參數的路由時，TypeScript 會要求你將參數作為物件傳遞，或作為回傳參數物件的函式傳遞。

讓我們看看物件風格的樣子：

```tsx
function Component() {
  return (
    <Link to="/blog/$postId" params={{ postId: '123' }}>
      Post 123
    </Link>
  )
}
```

這是函式風格的樣子：

```tsx
function Component() {
  return (
    <Link to="/blog/$postId" params={(prev) => ({ ...prev, postId: '123' })}>
      Post 123
    </Link>
  )
}
```

請注意，當你需要保留 URL 中其他路由已經存在的參數時，函式風格很有用。這是因為函式風格會接收當前參數作為引數，允許你根據需要修改它們並回傳最終的參數物件。

## 路徑參數的前綴和後綴

你也可以在路徑參數中使用 **前綴** 和 **後綴** 來建立更複雜的路由模式。這允許你匹配特定的 URL 結構，同時仍然捕獲動態區段。

當使用前綴或後綴時，你可以透過將路徑參數包裹在大括號 `{}` 中，並在變數名稱之前或之後放置前綴或後綴來定義它們。

### 定義前綴

前綴透過在大括號外、變數名稱之前放置前綴文字來定義。例如，如果你想匹配以 `post-` 開頭，後接文章 ID 的 URL，你可以這樣定義：

```tsx
// src/routes/posts/post-{$postId}.tsx
export const Route = createFileRoute('/posts/post-{$postId}')({
  component: PostComponent,
})

function PostComponent() {
  const { postId } = Route.useParams()
  // postId 將是 'post-' 之後的值
  return <div>Post ID: {postId}</div>
}
```

你甚至可以將前綴與萬用字元路由結合使用，以建立更複雜的模式：

```tsx
// src/routes/on-disk/storage-{$}
export const Route = createFileRoute('/on-disk/storage-{$postId}/$')({
  component: StorageComponent,
})

function StorageComponent() {
  const { _splat } = Route.useParams()
  // _splat 將是 'storage-' 之後的值
  // 例如 my-drive/documents/foo.txt
  return <div>Storage Location: /{_splat}</div>
}
```

### 定義後綴

後綴透過在大括號外、變數名稱之後放置後綴文字來定義。例如，如果你想匹配以 `txt` 結尾的檔案名稱 URL，你可以這樣定義：

```tsx
// src/routes/files/{$fileName}txt
export const Route = createFileRoute('/files/{$fileName}.txt')({
  component: FileComponent,
})

function FileComponent() {
  const { fileName } = Route.useParams()
  // fileName 將是 'txt' 之前的值
  return <div>File Name: {fileName}</div>
}
```

你也可以將後綴與萬用字元結合使用，以實現更複雜的路由模式：

```tsx
// src/routes/files/{$}[.]txt
export const Route = createFileRoute('/files/{$fileName}[.]txt')({
  component: FileComponent,
})

function FileComponent() {
  const { _splat } = Route.useParams()
  // _splat 將是 '.txt' 之前的值
  return <div>File Splat: {_splat}</div>
}
```

### 結合前綴和後綴

你可以結合前綴和後綴來建立非常特定的路由模式。例如，如果你想匹配以 `user-` 開頭並以 `.json` 結尾的 URL，你可以這樣定義：

```tsx
// src/routes/users/user-{$userId}.json
export const Route = createFileRoute('/users/user-{$userId}.json')({
  component: UserComponent,
})

function UserComponent() {
  const { userId } = Route.useParams()
  // userId 將是 'user-' 和 '.json' 之間的值
  return <div>User ID: {userId}</div>
}
```

與前面的範例類似，你也可以將萬用字元與前綴和後綴一起使用。盡情發揮吧！

## 可選路徑參數

可選路徑參數允許你定義可能存在或不存在於 URL 中的路由區段。它們使用 `{-$paramName}` 語法，並提供靈活的路由模式，其中某些參數是可選的。

### 定義可選參數

可選路徑參數使用帶有破折號前綴的大括號定義：`{-$paramName}`

```tsx
// 單一可選參數
// src/routes/posts/{-$category}.tsx
export const Route = createFileRoute('/posts/{-$category}')({
  component: PostsComponent,
})

// 多個可選參數
// src/routes/posts/{-$category}/{-$slug}.tsx
export const Route = createFileRoute('/posts/{-$category}/{-$slug}')({
  component: PostComponent,
})

// 混合必要和可選參數
// src/routes/users/$id/{-$tab}.tsx
export const Route = createFileRoute('/users/$id/{-$tab}')({
  component: UserComponent,
})
```

### 可選參數的運作方式

可選參數建立了靈活的 URL 模式：

- `/posts/{-$category}` 同時匹配 `/posts` 和 `/posts/tech`
- `/posts/{-$category}/{-$slug}` 匹配 `/posts`、`/posts/tech` 和 `/posts/tech/hello-world`
- `/users/$id/{-$tab}` 匹配 `/users/123` 和 `/users/123/settings`

當可選參數不存在於 URL 中時，其值在你的路由處理器和元件中將是 `undefined`。

### 存取可選參數

可選參數在你的元件中的運作方式與一般參數完全相同，但它們的值可能是 `undefined`：

```tsx
function PostsComponent() {
  const { category } = Route.useParams()

  return <div>{category ? `Posts in ${category}` : 'All Posts'}</div>
}
```

### 載入器中的可選參數

可選參數在載入器中可用，並且可能是 `undefined`：

```tsx
export const Route = createFileRoute('/posts/{-$category}')({
  loader: async ({ params }) => {
    // params.category 可能是 undefined
    return fetchPosts({ category: params.category })
  },
})
```

### beforeLoad 中的可選參數

可選參數也可以在 `beforeLoad` 處理器中運作：

```tsx
export const Route = createFileRoute('/posts/{-$category}')({
  beforeLoad: async ({ params }) => {
    if (params.category) {
      // 驗證分類是否存在
      await validateCategory(params.category)
    }
  },
})
```

### 進階可選參數模式

#### 使用前綴和後綴

可選參數支援前綴和後綴模式：

```tsx
// 檔案路由: /files/prefix{-$name}.txt
// 匹配: /files/prefix.txt 和 /files/prefixdocument.txt
export const Route = createFileRoute('/files/prefix{-$name}.txt')({
  component: FileComponent,
})

function FileComponent() {
  const { name } = Route.useParams()
  return <div>File: {name || 'default'}</div>
}
```

#### 全部都是可選參數

你可以建立所有參數都是可選的路由：

```tsx
// 路由: /{-$year}/{-$month}/{-$day}
// 匹配: /, /2023, /2023/12, /2023/12/25
export const Route = createFileRoute('/{-$year}/{-$month}/{-$day}')({
  component: DateComponent,
})

function DateComponent() {
  const { year, month, day } = Route.useParams()

  if (!year) return <div>Select a year</div>
  if (!month) return <div>Year: {year}</div>
  if (!day)
    return (
      <div>
        Month: {year}/{month}
      </div>
    )

  return (
    <div>
      Date: {year}/{month}/{day}
    </div>
  )
}
```

#### 可選參數與萬用字元

可選參數可以與萬用字元結合使用，以實現複雜的路由模式：

```tsx
// 路由: /docs/{-$version}/$
// 匹配: /docs/extra/path, /docs/v2/extra/path
export const Route = createFileRoute('/docs/{-$version}/$')({
  component: DocsComponent,
})

function DocsComponent() {
  const { version } = Route.useParams()
  const { _splat } = Route.useParams()

  return (
    <div>
      Version: {version || 'latest'}
      Path: {_splat}
    </div>
  )
}
```

### 使用可選參數進行導航

當導航到具有可選參數的路由時，你可以精細控制要包含哪些參數：

```tsx
function Navigation() {
  return (
    <div>
      {/* 使用可選參數進行導航 */}
      <Link to="/posts/{-$category}" params={{ category: 'tech' }}>
        Tech Posts
      </Link>

      {/* 不使用可選參數進行導航 */}
      <Link to="/posts/{-$category}" params={{ category: undefined }}>
        All Posts
      </Link>

      {/* 使用多個可選參數進行導航 */}
      <Link
        to="/posts/{-$category}/{-$slug}"
        params={{ category: 'tech', slug: 'react-tips' }}
      >
        Specific Post
      </Link>
    </div>
  )
}
```

### 可選參數的型別安全

TypeScript 為可選參數提供完整的型別安全：

```tsx
function PostsComponent() {
  // TypeScript 知道 category 可能是 undefined
  const { category } = Route.useParams() // category: string | undefined

  // 安全導航
  const categoryUpper = category?.toUpperCase()

  return <div>{categoryUpper || 'All Categories'}</div>
}

// 導航是型別安全且靈活的
<Link
  to="/posts/{-$category}"
  params={{ category: 'tech' }} // ✅ 有效 - 字串
>
  Tech Posts
</Link>

<Link
  to="/posts/{-$category}"
  params={{ category: 123 }} // ✅ 有效 - 數字 (自動字串化)
>
  Category 123
</Link>
```

## 使用可選路徑參數實現國際化 (i18n)

可選路徑參數非常適合實現國際化 (i18n) 路由模式。你可以使用前綴模式來處理多種語言，同時保持簡潔且 SEO 友善的 URL。

### 基於前綴的國際化

使用可選語言前綴來支援像 `/en/about`、`/fr/about` 或僅 `/about`（預設語言）這樣的 URL：

```tsx
// 路由: /{-$locale}/about
export const Route = createFileRoute('/{-$locale}/about')({
  component: AboutComponent,
})

function AboutComponent() {
  const { locale } = Route.useParams()
  const currentLocale = locale || 'en' // 預設為英文

  const content = {
    en: { title: 'About Us', description: 'Learn more about our company.' },
    fr: {
      title: 'À Propos',
      description: 'En savoir plus sur notre entreprise.',
    },
    es: {
      title: 'Acerca de',
      description: 'Conoce más sobre nuestra empresa.',
    },
  }

  return (
    <div>
      <h1>{content[currentLocale]?.title}</h1>
      <p>{content[currentLocale]?.description}</p>
    </div>
  )
}
```

此模式匹配：

- `/about`（預設語系）
- `/en/about`（明確的英文）
- `/fr/about`（法文）
- `/es/about`（西班牙文）

### 複雜的國際化模式

結合可選參數以實現更複雜的國際化路由：

```tsx
// 路由: /{-$locale}/blog/{-$category}/$slug
export const Route = createFileRoute('/{-$locale}/blog/{-$category}/$slug')({
  beforeLoad: async ({ params }) => {
    const locale = params.locale || 'en'
    const category = params.category

    // 驗證語系和分類
    const validLocales = ['en', 'fr', 'es', 'de']
    if (locale && !validLocales.includes(locale)) {
      throw new Error('Invalid locale')
    }

    return { locale, category }
  },
  loader: async ({ params, context }) => {
    const { locale } = context
    const { slug, category } = params

    return fetchBlogPost({ slug, category, locale })
  },
  component: BlogPostComponent,
})

function BlogPostComponent() {
  const { locale, category, slug } = Route.useParams()
  const data = Route.useLoaderData()

  return (
    <article>
      <h1>{data.title}</h1>
      <p>
        Category: {category || 'All'} | Language: {locale || 'en'}
      </p>
      <div>{data.content}</div>
    </article>
  )
}
```

這支援以下 URL：

- `/blog/tech/my-post`（預設語系，tech 分類）
- `/fr/blog/my-post`（法文，無分類）
- `/en/blog/tech/my-post`（明確的英文，tech 分類）
- `/es/blog/tecnologia/mi-post`（西班牙文，西班牙文分類）

### 語言導航

使用可選國際化參數與函式風格參數建立語言切換器：

```tsx
function LanguageSwitcher() {
  const currentParams = useParams({ strict: false })

  const languages = [
    { code: 'en', name: 'English' },
    { code: 'fr', name: 'Français' },
    { code: 'es', name: 'Español' },
  ]

  return (
    <div className="language-switcher">
      {languages.map(({ code, name }) => (
        <Link
          key={code}
          to="/{-$locale}/blog/{-$category}/$slug"
          params={(prev) => ({
            ...prev,
            locale: code === 'en' ? undefined : code, // 移除 'en' 以獲得簡潔的 URL
          })}
          className={currentParams.locale === code ? 'active' : ''}
        >
          {name}
        </Link>
      ))}
    </div>
  )
}
```

你也可以建立更複雜的語言切換邏輯：

```tsx
function AdvancedLanguageSwitcher() {
  const currentParams = useParams({ strict: false })

  const handleLanguageChange = (newLocale: string) => {
    return (prev: any) => {
      // 保留所有現有參數但更新語系
      const updatedParams = { ...prev }

      if (newLocale === 'en') {
        // 移除語系以獲得簡潔的英文 URL
        delete updatedParams.locale
      } else {
        updatedParams.locale = newLocale
      }

      return updatedParams
    }
  }

  return (
    <div className="language-switcher">
      <Link
        to="/{-$locale}/blog/{-$category}/$slug"
        params={handleLanguageChange('fr')}
      >
        Français
      </Link>

      <Link
        to="/{-$locale}/blog/{-$category}/$slug"
        params={handleLanguageChange('es')}
      >
        Español
      </Link>

      <Link
        to="/{-$locale}/blog/{-$category}/$slug"
        params={handleLanguageChange('en')}
      >
        English
      </Link>
    </div>
  )
}
```

### 使用可選參數實現進階國際化

使用可選參數組織國際化路由以實現靈活的語系處理：

```tsx
// 路由結構:
// routes/
//   {-$locale}/
//     index.tsx        // /, /en, /fr
//     about.tsx        // /about, /en/about, /fr/about
//     blog/
//       index.tsx      // /blog, /en/blog, /fr/blog
//       $slug.tsx      // /blog/post, /en/blog/post, /fr/blog/post

// routes/{-$locale}/index.tsx
export const Route = createFileRoute('/{-$locale}/')({
  component: HomeComponent,
})

function HomeComponent() {
  const { locale } = Route.useParams()
  const isRTL = ['ar', 'he', 'fa'].includes(locale || '')

  return (
    <div dir={isRTL ? 'rtl' : 'ltr'}>
      <h1>Welcome ({locale || 'en'})</h1>
      {/* 本地化內容 */}
    </div>
  )
}

// routes/{-$locale}/about.tsx
export const Route = createFileRoute('/{-$locale}/about')({
  component: AboutComponent,
})
```

### SEO 和標準 URL

正確處理國際化路由的 SEO：

```tsx
export const Route = createFileRoute('/{-$locale}/products/$id')({
  component: ProductComponent,
  head: ({ params, loaderData }) => {
    const locale = params.locale || 'en'
    const product = loaderData

    return {
      title: product.title[locale] || product.title.en,
      meta: [
        {
          name: 'description',
          content: product.description[locale] || product.description.en,
        },
        {
          property: 'og:locale',
          content: locale,
        },
      ],
      links: [
        // 標準 URL（始終使用預設語系格式）
        {
          rel: 'canonical',
          href: `https://example.com/products/${params.id}`,
        },
        // 替代語言版本
        {
          rel: 'alternate',
          hreflang: 'en',
          href: `https://example.com/products/${params.id}`,
        },
        {
          rel: 'alternate',
          hreflang: 'fr',
          href: `https://example.com/fr/products/${params.id}`,
        },
        {
          rel: 'alternate',
          hreflang: 'es',
          href: `https://example.com/es/products/${params.id}`,
        },
      ],
    }
  },
})
```

### 國際化的型別安全

確保你的國際化實作具有型別安全：

```tsx
// 定義支援的語系
type Locale = 'en' | 'fr' | 'es' | 'de'

// 型別安全的語系驗證
function validateLocale(locale: string | undefined): locale is Locale {
  return ['en', 'fr', 'es', 'de'].includes(locale as Locale)
}

export const Route = createFileRoute('/{-$locale}/shop/{-$category}')({
  beforeLoad: async ({ params }) => {
    const { locale } = params

    // 型別安全的語系驗證
    if (locale && !validateLocale(locale)) {
      throw redirect({
        to: '/shop/{-$category}',
        params: { category: params.category },
      })
    }

    return {
      locale: (locale as Locale) || 'en',
      isDefaultLocale: !locale || locale === 'en',
    }
  },
  component: ShopComponent,
})

function ShopComponent() {
  const { locale, category } = Route.useParams()
  const { isDefaultLocale } = Route.useRouteContext()

  // TypeScript 知道 locale 是 Locale | undefined
  // 而且我們已經在 beforeLoad 中驗證過它

  return (
    <div>
      <h1>Shop {category ? `- ${category}` : ''}</h1>
      <p>Language: {locale || 'en'}</p>
      {!isDefaultLocale && (
        <Link to="/shop/{-$category}" params={{ category }}>
          View in English
        </Link>
      )}
    </div>
  )
}
```

可選路徑參數為在 TanStack Router 應用程式中實現國際化提供了強大而靈活的基礎。無論你偏好基於前綴的方法還是組合方法，你都可以建立簡潔、SEO 友善的 URL，同時保持優秀的開發者體驗和型別安全。

## 允許的字元

預設情況下，路徑參數會使用 `encodeURIComponent` 進行轉義。如果你想允許其他有效的 URI 字元（例如 `@` 或 `+`），你可以在 [RouterOptions](../../api/router/RouterOptionsType.md#pathparamsallowedcharacters-property) 中指定。

使用範例：

```tsx
const router = createRouter({
  // ...
  pathParamsAllowedCharacters: ['@'],
})
```

以下是接受的允許字元列表：

- `;`
- `:`
- `@`
- `&`
- `=`
- `+`
- `$`
- `,`
