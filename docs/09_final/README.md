# 第9章: 応用・総合制作

## 学習目標

これまで学んだ知識を統合し、実践的なWebサイトを制作します。

- プロジェクト企画
- 設計とワイヤーフレーム
- 実装
- テストとデバッグ
- 公開と改善サイクル

**成果物**: 個人Webサイト完成

---

## 1. プロジェクトのアイデア

### 1-1. おすすめプロジェクト

**初級**:
- 個人ブログ
- ポートフォリオサイト
- ランディングページ

**中級**:
- ToDoアプリ（高機能版）
- レシピ共有サイト
- 読書記録アプリ

**上級**:
- SNS風アプリ
- Eコマースサイト
- SaaS（Software as a Service）

### 1-2. プロジェクトの選び方

チェックリスト:
- ✅ 自分が使いたいものか
- ✅ 技術的に実現可能か
- ✅ 2-4週間で完成できるか
- ✅ ポートフォリオに載せたいか

---

## 2. 設計フェーズ

### 2-1. 要件定義

**機能要件**:
- ユーザーができること
- 必要な画面
- データの種類

**非機能要件**:
- レスポンシブ対応
- パフォーマンス
- アクセシビリティ

### 2-2. ワイヤーフレーム

簡単な画面設計図を作成します。

**ツール**:
- [Figma](https://www.figma.com/)（無料）
- [Excalidraw](https://excalidraw.com/)（無料）
- 紙とペン

**例: ブログサイトの画面構成**

```
┌─────────────────────────────┐
│  Header (ナビゲーション)     │
├─────────────────────────────┤
│                             │
│  Hero Section               │
│  - タイトル                  │
│  - サブタイトル               │
│                             │
├─────────────────────────────┤
│  記事一覧                    │
│  ┌─────┐ ┌─────┐ ┌─────┐  │
│  │Card │ │Card │ │Card │  │
│  └─────┘ └─────┘ └─────┘  │
├─────────────────────────────┤
│  Footer                     │
└─────────────────────────────┘
```

### 2-3. データ設計

必要なデータ構造を定義します。

```typescript
// 例: ブログの型定義
interface Post {
  id: string;
  title: string;
  content: string;
  excerpt: string;
  coverImage: string;
  date: string;
  author: {
    name: string;
    avatar: string;
  };
  tags: string[];
}

interface Category {
  id: string;
  name: string;
  slug: string;
}
```

---

## 3. プロジェクト構成

### 3-1. ディレクトリ構造（推奨）

```
project/
├── src/
│   ├── app/                  # Next.js App Router
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── blog/
│   │   │   ├── page.tsx
│   │   │   └── [slug]/
│   │   │       └── page.tsx
│   │   └── api/
│   │       └── posts/
│   │           └── route.ts
│   ├── components/           # UIコンポーネント
│   │   ├── ui/              # 汎用UIパーツ
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   └── Input.tsx
│   │   ├── layout/          # レイアウト
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Navigation.tsx
│   │   └── features/        # 機能別
│   │       ├── blog/
│   │       └── auth/
│   ├── lib/                 # ユーティリティ
│   │   ├── api.ts
│   │   └── utils.ts
│   ├── hooks/               # カスタムフック
│   │   ├── useAuth.ts
│   │   └── usePosts.ts
│   ├── types/               # 型定義
│   │   └── index.ts
│   └── styles/              # グローバルスタイル
│       └── globals.css
├── public/                  # 静的ファイル
│   ├── images/
│   └── fonts/
├── .env.local               # 環境変数
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 4. 実装のベストプラクティス

### 4-1. コンポーネント設計

**Single Responsibility（単一責任）**:
```tsx
// ❌ 悪い例: 1つのコンポーネントで全部やる
function BlogPage() {
  // データ取得、状態管理、UI、全部ここ
}

// ✅ 良い例: 責任を分離
function BlogPage() {
  const { posts } = usePosts(); // データ取得
  return <PostList posts={posts} />; // UIは別コンポーネント
}
```

**Props Drilling を避ける**:
```tsx
// Context APIを使う
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  return useContext(ThemeContext);
}
```

### 4-2. 状態管理

**ローカル状態 vs グローバル状態**:

```tsx
// ローカル: 1つのコンポーネント内のみで使う
const [open, setOpen] = useState(false);

// グローバル: 複数のコンポーネントで共有
// Context API、Zustand、Jotaiなどを使用
```

### 4-3. エラーハンドリング

```tsx
// app/error.tsx
'use client'

export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="text-center">
        <h2 className="text-2xl font-bold mb-4">エラーが発生しました</h2>
        <p className="text-gray-600 mb-6">{error.message}</p>
        <button
          onClick={reset}
          className="px-6 py-2 bg-blue-500 text-white rounded"
        >
          再試行
        </button>
      </div>
    </div>
  );
}

// app/loading.tsx
export default function Loading() {
  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="animate-spin h-12 w-12 border-4 border-blue-500 border-t-transparent rounded-full" />
    </div>
  );
}
```

---

## 5. テストとデバッグ

### 5-1. チェックリスト

**機能テスト**:
- ✅ 全ページが正しく表示される
- ✅ リンクが正しく動作する
- ✅ フォームの送信が正しく動作する
- ✅ エラーハンドリングが動作する

**レスポンシブテスト**:
- ✅ モバイル（375px）
- ✅ タブレット（768px）
- ✅ デスクトップ（1024px以上）

**ブラウザテスト**:
- ✅ Chrome
- ✅ Safari
- ✅ Firefox
- ✅ Edge

**パフォーマンス**:
- ✅ Lighthouse スコア 90以上
- ✅ 画像最適化
- ✅ 不要なJavaScriptの削除

### 5-2. デバッグツール

```tsx
// 開発環境でのみログ出力
if (process.env.NODE_ENV === 'development') {
  console.log('Debug:', data);
}

// React Developer Tools
// Chrome拡張機能をインストール
```

---

## 6. 総合制作プロジェクト例

### 6-1. 個人ブログサイト

**機能**:
- 記事の一覧表示
- 記事の詳細表示
- カテゴリー別表示
- タグ検索
- お問い合わせフォーム

**技術スタック**:
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- Markdown (記事管理)

**実装の流れ**:

1. **プロジェクト作成**
```bash
npx create-next-app@latest my-blog
cd my-blog
npm run dev
```

2. **記事データの管理**
```markdown
# posts/first-post.md
---
title: "最初の投稿"
date: "2025-01-01"
tags: ["tech", "nextjs"]
---

記事の本文...
```

3. **記事の読み込み**
```typescript
// lib/posts.ts
import fs from 'fs';
import path from 'path';
import matter from 'gray-matter';

export function getAllPosts() {
  const postsDirectory = path.join(process.cwd(), 'posts');
  const filenames = fs.readdirSync(postsDirectory);

  return filenames.map((filename) => {
    const filePath = path.join(postsDirectory, filename);
    const fileContents = fs.readFileSync(filePath, 'utf8');
    const { data, content } = matter(fileContents);

    return {
      slug: filename.replace('.md', ''),
      ...data,
      content
    };
  });
}
```

4. **一覧ページ**
```tsx
// app/blog/page.tsx
import { getAllPosts } from '@/lib/posts';
import { PostCard } from '@/components/PostCard';

export default function BlogPage() {
  const posts = getAllPosts();

  return (
    <div className="container mx-auto px-4 py-12">
      <h1 className="text-4xl font-bold mb-8">ブログ</h1>
      <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        {posts.map((post) => (
          <PostCard key={post.slug} post={post} />
        ))}
      </div>
    </div>
  );
}
```

---

## 7. 改善サイクル

### 7-1. フィードバック収集

- 友人・家族に使ってもらう
- SNSで公開してフィードバックをもらう
- Google Analyticsでユーザー行動を分析

### 7-2. 継続的改善

1. **問題点の特定**
2. **優先順位付け**
3. **実装**
4. **テスト**
5. **デプロイ**

---

## 総合課題

### 課題: 自分だけのWebサイトを作ろう

以下のいずれかを選んで、完成させてください：

1. **ポートフォリオサイト**
   - 自己紹介
   - プロジェクト紹介
   - スキル一覧
   - お問い合わせフォーム

2. **個人ブログ**
   - 記事の一覧・詳細
   - カテゴリー分類
   - 検索機能
   - RSS配信

3. **趣味のWebアプリ**
   - 読書記録
   - 映画レビュー
   - レシピ管理

**要件**:
- ✅ レスポンシブデザイン
- ✅ SEO対策
- ✅ Vercelにデプロイ
- ✅ GitHubで公開
- ✅ README.mdに説明を記載

---

## まとめ

このコース全体で学んだこと：

- ✅ **第1章**: 環境構築
- ✅ **第2章**: HTML & CSS
- ✅ **第3章**: JavaScript基礎
- ✅ **第4章**: TypeScript
- ✅ **第5章**: React基礎
- ✅ **第6章**: Next.js
- ✅ **第7章**: UX向上
- ✅ **第8章**: 公開と運用
- ✅ **第9章**: 総合制作

おめでとうございます！あなたはWebフロントエンド開発の基礎から応用まで学び、実際にWebサイトを公開できるようになりました。

---

## 次のステップ

### さらに学ぶべきこと

**フロントエンド**:
- アニメーションライブラリ（Framer Motion）
- 状態管理（Zustand, Jotai）
- テスト（Jest, React Testing Library）

**バックエンド**:
- Next.js API Routes
- データベース（Prisma + PostgreSQL）
- 認証（NextAuth.js）

**DevOps**:
- Docker
- CI/CD
- モニタリング

---

## 参考リンク

- [Next.js公式ドキュメント](https://nextjs.org/docs)
- [React公式ドキュメント](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [MDN Web Docs](https://developer.mozilla.org/)
- [Web.dev](https://web.dev/) - パフォーマンスとベストプラクティス

---

## コミュニティ

- [Next.js Discord](https://discord.com/invite/bUG2bvbtHy)
- [Reactiflux Discord](https://www.reactiflux.com/)
- [Stack Overflow](https://stackoverflow.com/)
- [Qiita](https://qiita.com/)
- [Zenn](https://zenn.dev/)

---

**おつかれさまでした！これからも学び続けて、素晴らしいWebサイトを作っていきましょう！**
