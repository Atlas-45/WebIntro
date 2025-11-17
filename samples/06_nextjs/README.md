# 第6章: Next.js入門 - サンプルコード

複数ページサイトのサンプルです。

## プロジェクト構造

```
portfolio/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── about/
│   │   │   └── page.tsx
│   │   ├── projects/
│   │   │   ├── page.tsx
│   │   │   └── [id]/
│   │   │       └── page.tsx
│   │   └── contact/
│   │       └── page.tsx
│   └── components/
│       ├── Navigation.tsx
│       └── Footer.tsx
└── public/
    └── images/
```

## セットアップ

```bash
npx create-next-app@latest portfolio
cd portfolio
npm run dev
```

## 主要機能

- App Routerによるルーティング
- 共通レイアウト（ヘッダー・フッター）
- 動的ルーティング（プロジェクト詳細）
- 画像最適化
- メタデータ管理

## ページ構成

- `/` - トップページ
- `/about` - 私について
- `/projects` - プロジェクト一覧
- `/projects/[id]` - プロジェクト詳細
- `/contact` - お問い合わせ

## 学習ポイント

1. ファイルベースルーティング
2. レイアウトの共有
3. Linkコンポーネントでのナビゲーション
4. Imageコンポーネントでの最適化
