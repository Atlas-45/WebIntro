# 第9章: 応用・総合制作 - サンプルコード

個人ブログサイトのサンプルです。

## プロジェクト構造

```
blog/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── blog/
│   │   │   ├── page.tsx
│   │   │   └── [slug]/
│   │   │       └── page.tsx
│   │   └── about/
│   │       └── page.tsx
│   ├── components/
│   │   ├── PostCard.tsx
│   │   ├── Header.tsx
│   │   └── Footer.tsx
│   └── lib/
│       └── posts.ts
├── posts/                # Markdownファイル
│   ├── first-post.md
│   └── second-post.md
└── public/
    └── images/
```

## セットアップ

```bash
npx create-next-app@latest my-blog
cd my-blog
npm install gray-matter
npm run dev
```

## 記事の作成

`posts/first-post.md`:

```markdown
---
title: "最初の投稿"
date: "2025-01-01"
excerpt: "これは最初の投稿です"
coverImage: "/images/first-post.jpg"
tags: ["tech", "nextjs"]
---

# 本文

記事の内容をここに書きます...
```

## 主要機能

- Markdownベースの記事管理
- 記事一覧ページ
- 記事詳細ページ
- タグ別フィルタリング
- レスポンシブデザイン
- SEO対策

## 学習ポイント

1. プロジェクト全体の設計
2. Markdownファイルの解析
3. 動的ルーティング
4. コンポーネント設計
5. デプロイまでの一連の流れ

## 拡張アイデア

- コメント機能
- 検索機能
- RSS配信
- ダークモード
- 目次自動生成
- 読了時間の表示
- 関連記事の表示

## デプロイ

```bash
git add .
git commit -m "Complete blog"
git push
# Vercelで自動デプロイ
```
