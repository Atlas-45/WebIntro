# 第6章: Next.js入門

## 学習目標

Next.jsの機能を理解し、複数ページのWebサイトを作成します。

- App Routerによるルーティング
- レイアウトとナビゲーション
- 画像最適化
- メタデータ管理
- 静的生成とサーバーサイドレンダリング

**成果物**: 複数ページサイト

---

## 1. Next.jsとは

React向けのフルスタックフレームワークです。

**主な機能**:
- ファイルベースルーティング
- 画像最適化
- SEO対応
- サーバーサイドレンダリング（SSR）
- 静的サイト生成（SSG）

---

## 2. App Routerによるルーティング

### 2-1. 基本的なルーティング

```
app/
├── page.tsx           # / (トップページ)
├── about/
│   └── page.tsx       # /about
├── blog/
│   ├── page.tsx       # /blog
│   └── [slug]/
│       └── page.tsx   # /blog/:slug
└── contact/
    └── page.tsx       # /contact
```

### 2-2. ページの作成

#### `app/page.tsx` (トップページ)

```tsx
export default function Home() {
  return (
    <main className="min-h-screen p-24">
      <h1 className="text-4xl font-bold">ホームページ</h1>
      <p className="mt-4">Next.jsへようこそ！</p>
    </main>
  );
}
```

#### `app/about/page.tsx`

```tsx
export default function About() {
  return (
    <main className="min-h-screen p-24">
      <h1 className="text-4xl font-bold">私について</h1>
      <p className="mt-4">自己紹介ページです。</p>
    </main>
  );
}
```

---

## 3. レイアウトとナビゲーション

### 3-1. ルートレイアウト

`app/layout.tsx` で全ページ共通のレイアウトを定義します。

```tsx
import './globals.css';
import { Navigation } from '@/components/Navigation';

export const metadata = {
  title: 'My Website',
  description: 'Next.jsで作ったWebサイト',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ja">
      <body>
        <Navigation />
        {children}
      </body>
    </html>
  );
}
```

### 3-2. ナビゲーションコンポーネント

`components/Navigation.tsx`:

```tsx
import Link from 'next/link';

export function Navigation() {
  const links = [
    { href: '/', label: 'ホーム' },
    { href: '/about', label: '私について' },
    { href: '/blog', label: 'ブログ' },
    { href: '/contact', label: 'お問い合わせ' },
  ];

  return (
    <nav className="bg-blue-600 text-white">
      <div className="container mx-auto px-4 py-4">
        <ul className="flex gap-6">
          {links.map((link) => (
            <li key={link.href}>
              <Link
                href={link.href}
                className="hover:underline"
              >
                {link.label}
              </Link>
            </li>
          ))}
        </ul>
      </div>
    </nav>
  );
}
```

---

## 4. 画像最適化

Next.jsの `Image` コンポーネントを使います。

```tsx
import Image from 'next/image';

export default function Profile() {
  return (
    <div>
      <Image
        src="/images/profile.jpg"
        alt="プロフィール写真"
        width={300}
        height={300}
        className="rounded-full"
        priority // 最優先で読み込み
      />
    </div>
  );
}
```

**メリット**:
- 自動的にWebPフォーマットに変換
- 遅延読み込み
- レスポンシブ対応

---

## 5. 動的ルーティング

### 5-1. ブログページの実装

`app/blog/[slug]/page.tsx`:

```tsx
interface PageProps {
  params: {
    slug: string;
  };
}

export default function BlogPost({ params }: PageProps) {
  return (
    <main className="container mx-auto p-8">
      <h1 className="text-4xl font-bold">
        ブログ記事: {params.slug}
      </h1>
    </main>
  );
}
```

アクセス例:
- `/blog/first-post` → slug = "first-post"
- `/blog/hello-world` → slug = "hello-world"

---

## 6. メタデータ管理

### 6-1. 静的メタデータ

```tsx
export const metadata = {
  title: 'ブログ | My Website',
  description: 'テクノロジーに関するブログ',
};

export default function Blog() {
  return <div>...</div>;
}
```

### 6-2. 動的メタデータ

```tsx
export async function generateMetadata({ params }: PageProps) {
  return {
    title: `${params.slug} | ブログ`,
    description: `${params.slug}についての記事`,
  };
}
```

---

## 7. データフェッチング

### 7-1. サーバーコンポーネントでのフェッチ

```tsx
interface Post {
  id: number;
  title: string;
  body: string;
}

export default async function Posts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts');
  const posts: Post[] = await res.json();

  return (
    <div className="container mx-auto p-8">
      <h1 className="text-3xl font-bold mb-6">投稿一覧</h1>
      <div className="space-y-4">
        {posts.slice(0, 10).map((post) => (
          <div key={post.id} className="border rounded-lg p-4">
            <h2 className="text-xl font-semibold">{post.title}</h2>
            <p className="text-gray-600 mt-2">{post.body}</p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## 8. 複数ページサイトの実装

### プロジェクト構造

```
src/
├── app/
│   ├── layout.tsx        # ルートレイアウト
│   ├── page.tsx          # ホーム
│   ├── about/
│   │   └── page.tsx      # 私について
│   ├── projects/
│   │   ├── page.tsx      # プロジェクト一覧
│   │   └── [id]/
│   │       └── page.tsx  # プロジェクト詳細
│   └── contact/
│       └── page.tsx      # お問い合わせ
├── components/
│   ├── Navigation.tsx
│   ├── Footer.tsx
│   └── ProjectCard.tsx
└── public/
    └── images/
```

---

## ミニ課題

### 課題1: ポートフォリオサイトを作成

以下のページを含むポートフォリオサイトを作成してください。

- トップページ
- 私について
- プロジェクト一覧
- お問い合わせ

### 課題2: フッターを追加

全ページ共通のフッターコンポーネントを作成してください。

<details>
<summary>解答例</summary>

```tsx
// components/Footer.tsx
export function Footer() {
  return (
    <footer className="bg-gray-800 text-white py-8 mt-auto">
      <div className="container mx-auto px-4 text-center">
        <p>&copy; 2025 Your Name. All rights reserved.</p>
      </div>
    </footer>
  );
}

// app/layout.tsx に追加
import { Footer } from '@/components/Footer';

export default function RootLayout({ children }) {
  return (
    <html lang="ja">
      <body className="flex flex-col min-h-screen">
        <Navigation />
        <main className="flex-1">{children}</main>
        <Footer />
      </body>
    </html>
  );
}
```

</details>

---

## よくあるエラーと解決策

### エラー1: `Image with src "..." is missing required "width" and "height" properties`

**解決策**: widthとheightを指定

```tsx
<Image src="..." alt="..." width={500} height={300} />
```

### エラー2: `You're importing a component that needs useState. It only works in a Client Component`

**解決策**: ファイル先頭に `'use client'` を追加

---

## まとめ

この章では以下のことを学びました：

- ✅ App Routerによるルーティング
- ✅ レイアウトとナビゲーション
- ✅ 画像最適化
- ✅ メタデータ管理
- ✅ 複数ページサイトの作成

次の章では、UX向上のテクニックを学びます。

---

## 参考リンク

- [Next.js公式ドキュメント](https://nextjs.org/docs)
- [App Routerガイド](https://nextjs.org/docs/app)
