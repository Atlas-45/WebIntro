# 第1章: 環境構築 - サンプルコード

このディレクトリには、第1章で作成するHello Worldアプリのサンプルコードが含まれています。

## セットアップ手順

### 1. Next.jsプロジェクトの作成

以下のコマンドを実行して、新しいNext.jsプロジェクトを作成します：

```bash
npx create-next-app@latest hello-world
```

質問には以下のように答えてください：

```
✔ Would you like to use TypeScript? … Yes
✔ Would you like to use ESLint? … Yes
✔ Would you like to use Tailwind CSS? … Yes
✔ Would you like to use `src/` directory? … Yes
✔ Would you like to use App Router? … Yes
✔ Would you like to customize the default import alias? … No
```

### 2. プロジェクトディレクトリに移動

```bash
cd hello-world
```

### 3. Hello Worldページの作成

`src/app/page.tsx` を以下の内容に置き換えます：

```tsx
export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <h1 className="text-4xl font-bold">Hello World!</h1>
      <p className="mt-4 text-xl">私の最初のNext.jsアプリです</p>
    </main>
  )
}
```

### 4. 開発サーバーの起動

```bash
npm run dev
```

ブラウザで `http://localhost:3000` にアクセスして、Hello Worldページを確認してください。

## ディレクトリ構造

```
hello-world/
├── src/
│   └── app/
│       ├── layout.tsx
│       ├── page.tsx        # メインページ（Hello World）
│       └── globals.css
├── public/
├── package.json
├── tsconfig.json
├── next.config.js
└── tailwind.config.ts
```

## 拡張課題

### 課題1: 自己紹介ページ

`page.tsx`を編集して、自己紹介ページを作成してみましょう：

```tsx
export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <h1 className="text-4xl font-bold mb-8">自己紹介</h1>

      <div className="max-w-2xl text-center">
        <h2 className="text-2xl font-semibold mb-4">名前</h2>
        <p className="mb-6">山田太郎です</p>

        <h2 className="text-2xl font-semibold mb-4">趣味</h2>
        <p className="mb-6">
          プログラミングと読書が好きです。
          最近はWeb開発に興味があります。
        </p>

        <h2 className="text-2xl font-semibold mb-4">学びたいこと</h2>
        <p>
          ReactとNext.jsを使って、
          自分のポートフォリオサイトを作りたいです。
        </p>
      </div>
    </main>
  )
}
```

### 課題2: スタイルのカスタマイズ

Tailwind CSSのクラスを使って、以下の変更を加えてみましょう：

- 背景色を変える（例: `bg-gradient-to-br from-blue-50 to-indigo-100`）
- テキストの色を変える（例: `text-blue-900`）
- ホバーエフェクトを追加する

## トラブルシューティング

### ポート3000が使用中の場合

```bash
npm run dev -- -p 3001
```

### 依存関係のエラーが出る場合

```bash
rm -rf node_modules package-lock.json
npm install
```

### ブラウザで表示されない場合

1. ターミナルでエラーメッセージを確認
2. ブラウザのキャッシュをクリア
3. `http://localhost:3000` のURLを再確認
