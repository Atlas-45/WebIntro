# 第6章: Next.js入門

## 学習目標

Next.jsの機能を理解し、複数ページのWebサイトを作成します。

- **なぜNext.jsが必要なのかを深く理解する**
- **レンダリング戦略（SSR、SSG、CSR）の違いと使い分けを理解する**
- **ルーティングの仕組みを理解する**
- App Routerによるルーティング
- レイアウトとナビゲーション
- 画像最適化
- メタデータ管理
- 静的生成とサーバーサイドレンダリング

**成果物**: 複数ページサイト

---

## 0. Next.jsの本質を理解する

### 0-1. なぜNext.jsが必要なのか - 深掘り

**React単体の問題点**:

Reactだけでアプリを作ると、いくつかの問題に直面します：

**問題1: ページ遷移が複雑**

```tsx
// React単体の場合
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/blog/:id" element={<BlogPost />} />
      </Routes>
    </BrowserRouter>
  );
}

// ルーティングを自分で設定する必要がある
// URLとコンポーネントの対応を手動で管理
```

**問題2: SEO（検索エンジン最適化）が難しい**

Reactは「CSR（Client Side Rendering）」です：

```
1. ユーザーがページにアクセス
   ↓
2. サーバーが空っぽのHTMLを返す
   <div id="root"></div>
   ↓
3. JavaScriptをダウンロード
   ↓
4. JavaScriptが実行される
   ↓
5. Reactがコンテンツを描画
```

**問題点**:
- Googleのクローラーが来たとき、最初は空っぽのHTML
- JavaScriptが実行されないとコンテンツが見えない
- SEOに不利

**問題3: 初回の読み込みが遅い**

```
1. HTMLダウンロード（小さい）
2. CSSダウンロード
3. JavaScriptダウンロード（大きい！）
4. JavaScriptパース
5. React初期化
6. コンポーネントレンダリング
7. データフェッチ
8. 再レンダリング

→ ユーザーが内容を見られるまで時間がかかる
```

### 0-2. Next.jsの解決策

**解決策1: ファイルベースルーティング**

```
app/
├── page.tsx              → /
├── about/
│   └── page.tsx          → /about
└── blog/
    └── [id]/
        └── page.tsx      → /blog/:id

ファイルを置くだけで自動的にルーティングが設定される！
```

**解決策2: サーバーサイドレンダリング（SSR）**

```
1. ユーザーがページにアクセス
   ↓
2. サーバーでReactを実行
   ↓
3. 完成したHTMLを生成
   ↓
4. HTMLをユーザーに送信
   ↓
5. ブラウザがHTMLを表示（即座に内容が見える！）
   ↓
6. JavaScriptをダウンロード（バックグラウンド）
   ↓
7. Reactがハイドレーション（インタラクティブになる）
```

**メリット**:
- SEOに強い（最初から完成したHTMLが存在）
- 初回表示が速い（JavaScriptを待たずに表示）

**解決策3: 静的サイト生成（SSG）**

```
ビルド時:
1. 全ページのHTMLを事前生成
2. 静的ファイルとして保存

ユーザーがアクセス時:
1. 事前生成されたHTMLを即座に返す
2. 超高速！
```

### 0-3. レンダリング戦略の比較

**CSR（Client Side Rendering）- Reactのデフォルト**

```
サーバー: 空のHTML送信 → 終了
ブラウザ: JavaScriptダウンロード → 実行 → レンダリング
```

**メリット**:
- サーバーの負荷が低い
- インタラクティブな操作が得意

**デメリット**:
- 初回表示が遅い
- SEOに弱い
- JavaScriptが無効だと何も表示されない

**SSR（Server Side Rendering）- Next.jsの強み**

```
サーバー: HTMLを生成 → 送信
ブラウザ: HTMLを表示（速い！） → JavaScriptで機能追加
```

**メリット**:
- 初回表示が速い
- SEOに強い
- 動的なコンテンツに対応

**デメリット**:
- サーバーの負荷が高い
- サーバーが必要

**SSG（Static Site Generation）- 最速**

```
ビルド時: HTMLを全部生成
アクセス時: 静的ファイルを返すだけ
```

**メリット**:
- 最速の表示速度
- サーバーレス対応（CDNだけでOK）
- SEOに強い

**デメリット**:
- ビルドに時間がかかる
- 動的コンテンツは苦手

**視覚的な比較**:

```
【初回表示の速さ】
SSG > SSR > CSR

【動的コンテンツへの対応】
CSR > SSR > SSG

【SEOの強さ】
SSG = SSR > CSR

【サーバー負荷】
SSG（なし） < CSR < SSR
```

### 0-4. Next.jsの選択を自動化

Next.jsの素晴らしい点は、**ページごとに最適な戦略を選べる**こと：

```tsx
// SSG: ビルド時に生成（ブログ記事など）
export default async function BlogPost({ params }) {
  const post = await fetchPost(params.id);
  return <Article post={post} />;
}

// SSR: リクエストごとに生成（ユーザー専用ページなど）
export const dynamic = 'force-dynamic';
export default async function Dashboard() {
  const user = await getCurrentUser();
  return <Dashboard user={user} />;
}

// CSR: クライアント側で動的（インタラクティブなUI）
'use client'
export default function InteractiveComponent() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

### 0-5. Next.jsのハイドレーション

**ハイドレーションとは**:

サーバーから送られた静的なHTMLに、Reactの「魂」を吹き込むプロセスです。

```
ステップ1: サーバーがHTMLを生成
<button>クリック</button>

ステップ2: ブラウザに送信・表示
ユーザーにはボタンが見える（でもまだクリックできない）

ステップ3: JavaScriptダウンロード

ステップ4: Reactがハイドレーション
既存のHTMLとReactコンポーネントを「結びつける」

ステップ5: 完了
ボタンがクリックできるようになる！
```

**なぜこの仕組みが優れているのか**:

```
従来のCSR:
0秒: 空白画面
3秒: ローディング中...
5秒: やっとコンテンツ表示

Next.js SSR+ハイドレーション:
0秒: コンテンツ表示（読める！）
2秒: インタラクティブに（操作できる！）

→ ユーザー体験が大幅に向上
```

### 0-6. 実際の使用例と選択基準

**どの戦略を選ぶべきか**:

| ページの種類 | 推奨戦略 | 理由 |
|------------|---------|------|
| トップページ | SSG | 全員に同じ内容、高速表示が重要 |
| ブログ記事 | SSG | 内容が変わらない、SEO重要 |
| ユーザーダッシュボード | SSR | ユーザーごとに異なる |
| リアルタイムチャット | CSR | 常に変化、インタラクティブ |
| 商品一覧 | ISR | 定期的に更新、でも高速表示したい |

**ISR（Incremental Static Regeneration）**:

SSGとSSRの良いとこ取り：

```tsx
// 60秒ごとに再生成
export const revalidate = 60;

export default async function ProductList() {
  const products = await fetchProducts();
  return <ProductGrid products={products} />;
}
```

```
最初のアクセス: 静的ファイルを返す（速い）
60秒後: バックグラウンドで再生成
次のアクセス: 新しい静的ファイルを返す
```

---

## 1. Next.jsとは

### 1-0. Next.jsの歴史と現在

- **2016年**: Vercel（旧Zeit）が開発
- **2020年**: Next.js 10でImage最適化
- **2022年**: App Router登場（革命的な変更）
- **現在**: React公式が推奨するフレームワーク

React向けのフルスタックフレームワークです。

**主な機能**:
- ファイルベースルーティング（自動でルート設定）
- 画像最適化（自動でWebP変換、遅延読み込み）
- SEO対応（メタタグ管理、サイトマップ）
- サーバーサイドレンダリング（SSR）
- 静的サイト生成（SSG）
- API Routes（バックエンド機能）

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

## この章で習得すべきスキル

学習を完了したら、以下の項目をチェックしてください：

### 基礎知識の理解
- [ ] CSR, SSR, SSG, ISRの違いを理解している
- [ ] Hydrationの概念を理解している
- [ ] ファイルベースルーティングの仕組みを理解している
- [ ] App Routerの基本概念を理解している

### ルーティング
- [ ] app/ディレクトリの構造を理解している
- [ ] page.tsxの役割を理解している
- [ ] layout.tsxの役割を理解している
- [ ] 動的ルート（[id]）を作成できる
- [ ] Linkコンポーネントでナビゲーションできる

### データフェッチング
- [ ] Server Componentでデータを取得できる
- [ ] async/awaitでデータフェッチングできる
- [ ] loading.tsxでローディング状態を表示できる
- [ ] error.tsxでエラーハンドリングできる

### 画像最適化
- [ ] next/imageのImageコンポーネントを使える
- [ ] 画像の最適化の利点を理解している
- [ ] widthとheightを指定できる
- [ ] priorityプロパティの使い方を理解している

### スタイリング
- [ ] CSS Modulesを使える
- [ ] Tailwind CSSを使える
- [ ] グローバルスタイルとローカルスタイルを使い分けられる

### 実践スキル
- [ ] 複数ページのサイトを作成できる
- [ ] ナビゲーションを実装できる
- [ ] レイアウトを共通化できる
- [ ] ブログのような記事一覧・詳細ページを作成できる

### 次のステップへの準備
- [ ] フォームバリデーションの必要性を理解している
- [ ] APIとの連携方法を理解している

---

## 参考リンク

- [Next.js公式ドキュメント](https://nextjs.org/docs)
- [App Routerガイド](https://nextjs.org/docs/app)
