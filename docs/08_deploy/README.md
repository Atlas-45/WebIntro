# 第8章: 公開と運用

## 学習目標

Webサイトを実際に公開し、運用する方法を学びます。

- Vercelへのデプロイ
- カスタムドメインの設定
- 環境変数の管理
- SEO対策
- パフォーマンス最適化
- アナリティクス設定

**成果物**: 公開Webサイト

---

## 1. Vercelへのデプロイ

### 1-1. Vercelとは

Next.jsの開発元が提供する、最も簡単なホスティングサービスです。

**特徴**:
- Next.jsに最適化
- 無料プランあり
- 自動デプロイ
- カスタムドメイン対応
- 世界中のCDN

### 1-2. デプロイ手順

#### ステップ1: GitHubにプッシュ

```bash
# Gitの初期化（まだの場合）
git init
git add .
git commit -m "Initial commit"

# GitHubリポジトリの作成後
git remote add origin https://github.com/username/repository.git
git push -u origin main
```

#### ステップ2: Vercelアカウント作成

1. [Vercel](https://vercel.com/)にアクセス
2. 「Sign Up」からGitHubアカウントで登録

#### ステップ3: プロジェクトをインポート

1. Vercelダッシュボードで「Add New...」→「Project」
2. GitHubリポジトリを選択
3. 「Import」をクリック

#### ステップ4: デプロイ設定

```
Framework Preset: Next.js
Build Command: npm run build
Output Directory: .next
Install Command: npm install
```

#### ステップ5: デプロイ

「Deploy」ボタンをクリック → 数分で公開完了！

> **📸 スクリーンショット**: Vercelのデプロイ画面

---

## 2. 環境変数の管理

### 2-1. ローカル環境

`.env.local` ファイルを作成：

```bash
# .env.local
NEXT_PUBLIC_API_KEY=your_api_key_here
DATABASE_URL=postgres://...
```

**注意**:
- `NEXT_PUBLIC_` プレフィックス = ブラウザで使える
- プレフィックスなし = サーバーのみで使える
- `.env.local` は `.gitignore` に追加

### 2-2. Vercelでの環境変数設定

1. Vercelダッシュボード → プロジェクト → Settings
2. Environment Variables タブ
3. 環境変数を追加
4. 「Save」→ 再デプロイ

### 2-3. 環境変数の使用

```typescript
// サーバーコンポーネント
const apiKey = process.env.API_KEY;

// クライアントコンポーネント
const publicKey = process.env.NEXT_PUBLIC_API_KEY;
```

---

## 3. カスタムドメインの設定

### 3-1. ドメインの取得

おすすめのドメインレジストラ:
- [Google Domains](https://domains.google/)
- [Namecheap](https://www.namecheap.com/)
- [お名前.com](https://www.onamae.com/)

### 3-2. Vercelでドメインを設定

1. Vercelダッシュボード → プロジェクト → Settings
2. Domains タブ
3. ドメイン名を入力（例: `example.com`）
4. DNSレコードを設定（指示通りに設定）

**DNSレコード例**:
```
Type: A
Name: @
Value: 76.76.21.21

Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

---

## 4. SEO対策

### 4-1. メタデータの最適化

```tsx
// app/layout.tsx
export const metadata = {
  title: {
    default: 'サイト名',
    template: '%s | サイト名'
  },
  description: 'サイトの説明文',
  keywords: ['Next.js', 'React', 'TypeScript'],
  authors: [{ name: 'あなたの名前' }],
  openGraph: {
    title: 'サイト名',
    description: 'サイトの説明文',
    url: 'https://example.com',
    siteName: 'サイト名',
    images: [
      {
        url: 'https://example.com/og-image.jpg',
        width: 1200,
        height: 630,
      }
    ],
    locale: 'ja_JP',
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'サイト名',
    description: 'サイトの説明文',
    images: ['https://example.com/twitter-image.jpg'],
  },
};
```

### 4-2. sitemap.xml の生成

```typescript
// app/sitemap.ts
import { MetadataRoute } from 'next';

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
      changeFrequency: 'yearly',
      priority: 1,
    },
    {
      url: 'https://example.com/about',
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
    {
      url: 'https://example.com/blog',
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 0.5,
    },
  ];
}
```

### 4-3. robots.txt の設定

```typescript
// app/robots.ts
import { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: '*',
      allow: '/',
      disallow: '/private/',
    },
    sitemap: 'https://example.com/sitemap.xml',
  };
}
```

---

## 5. パフォーマンス最適化

### 5-1. 画像最適化

```tsx
import Image from 'next/image';

<Image
  src="/hero.jpg"
  alt="ヒーロー画像"
  width={1200}
  height={600}
  priority // LCP対策
  quality={85} // 品質調整
/>
```

### 5-2. フォントの最適化

```tsx
// app/layout.tsx
import { Inter } from 'next/font/google';

const inter = Inter({ subsets: ['latin'] });

export default function RootLayout({ children }) {
  return (
    <html lang="ja" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

### 5-3. 動的インポート

```tsx
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('@/components/HeavyComponent'), {
  loading: () => <p>読み込み中...</p>,
  ssr: false // クライアントのみでレンダリング
});
```

---

## 6. アナリティクス

### 6-1. Google Analyticsの設定

```tsx
// app/layout.tsx
import Script from 'next/script';

export default function RootLayout({ children }) {
  return (
    <html lang="ja">
      <head>
        <Script
          src={`https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX`}
          strategy="afterInteractive"
        />
        <Script id="google-analytics" strategy="afterInteractive">
          {`
            window.dataLayer = window.dataLayer || [];
            function gtag(){dataLayer.push(arguments);}
            gtag('js', new Date());
            gtag('config', 'G-XXXXXXXXXX');
          `}
        </Script>
      </head>
      <body>{children}</body>
    </html>
  );
}
```

### 6-2. Vercel Analytics

```bash
npm install @vercel/analytics
```

```tsx
// app/layout.tsx
import { Analytics } from '@vercel/analytics/react';

export default function RootLayout({ children }) {
  return (
    <html lang="ja">
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

---

## 7. 継続的デプロイ（CI/CD）

### 7-1. 自動デプロイの仕組み

Vercelは自動的に以下を実行します：

1. GitHubにプッシュ
2. Vercelが検知
3. ビルド実行
4. デプロイ
5. プレビューURL発行

### 7-2. プレビューデプロイ

- `main` ブランチ → 本番環境
- それ以外のブランチ → プレビュー環境

```bash
git checkout -b feature/new-page
git add .
git commit -m "Add new page"
git push origin feature/new-page
# → プレビューURLが自動生成される
```

---

## ミニ課題

### 課題1: ポートフォリオサイトをデプロイ

これまで作成したポートフォリオサイトをVercelにデプロイしてください。

### 課題2: SEO対策を実施

以下を追加してください：
- Open Graphメタタグ
- sitemap.xml
- robots.txt

### 課題3: パフォーマンスチェック

[PageSpeed Insights](https://pagespeed.web.dev/)でスコアを確認し、改善してください。

---

## よくあるエラーと解決策

### エラー1: `Build failed`

**原因**: TypeScriptエラーやビルドエラー

**解決策**:
```bash
# ローカルでビルド確認
npm run build
```

### エラー2: 環境変数が読み込まれない

**原因**: Vercelに環境変数を設定していない

**解決策**: Vercelダッシュボードで環境変数を設定後、再デプロイ

### エラー3: ドメインが反映されない

**原因**: DNS設定の反映待ち

**解決策**: 最大48時間待つ（通常は数時間）

---

## まとめ

この章では以下のことを学びました：

- ✅ Vercelへのデプロイ方法
- ✅ 環境変数の管理
- ✅ カスタムドメインの設定
- ✅ SEO対策
- ✅ パフォーマンス最適化
- ✅ アナリティクスの設定

次の章では、応用的なテーマに取り組みます。

---

## 参考リンク

- [Vercel公式ドキュメント](https://vercel.com/docs)
- [Next.js デプロイガイド](https://nextjs.org/docs/deployment)
- [Google Search Console](https://search.google.com/search-console)
- [PageSpeed Insights](https://pagespeed.web.dev/)
