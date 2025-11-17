# 第8章: 公開と運用 - サンプルコード

Vercelデプロイのサンプルです。

## デプロイ手順

### 1. GitHubにプッシュ

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/repository.git
git push -u origin main
```

### 2. Vercelにデプロイ

1. [Vercel](https://vercel.com/)にアクセス
2. GitHubアカウントでログイン
3. "Add New Project"をクリック
4. リポジトリを選択
5. "Deploy"をクリック

### 3. 環境変数の設定

Vercelダッシュボード → Settings → Environment Variables

```
NEXT_PUBLIC_API_KEY=your_api_key
DATABASE_URL=your_database_url
```

## SEO対策サンプル

### メタデータ

```tsx
// app/layout.tsx
export const metadata = {
  title: 'My Website',
  description: 'サイトの説明',
  openGraph: {
    title: 'My Website',
    description: 'サイトの説明',
    images: ['/og-image.jpg'],
  },
};
```

### sitemap.ts

```tsx
// app/sitemap.ts
export default function sitemap() {
  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
    },
  ];
}
```

## パフォーマンスチェック

```bash
# Lighthouseでチェック
npm run build
npm start
# Chrome DevToolsでLighthouseを実行
```

## 学習ポイント

1. Gitによるバージョン管理
2. Vercelへのデプロイ
3. 環境変数の管理
4. SEO対策の実装
5. パフォーマンス最適化
