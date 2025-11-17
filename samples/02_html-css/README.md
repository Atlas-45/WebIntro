# 第2章: HTML & CSS - サンプルコード

個人プロフィールページのサンプルコードです。

## セットアップ

```bash
npx create-next-app@latest profile-page
cd profile-page
npm run dev
```

## 完成版コード

### `src/app/page.tsx`

```tsx
export default function Profile() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 py-12 px-4">
      <div className="max-w-4xl mx-auto">
        {/* ヘッダーセクション */}
        <header className="bg-white rounded-lg shadow-lg p-8 mb-8">
          <div className="flex flex-col md:flex-row items-center gap-6">
            <div className="w-32 h-32 bg-gradient-to-br from-blue-400 to-indigo-600 rounded-full flex items-center justify-center text-white text-4xl font-bold">
              YT
            </div>
            <div className="text-center md:text-left">
              <h1 className="text-3xl font-bold text-gray-800 mb-2">
                山田 太郎
              </h1>
              <p className="text-xl text-gray-600">
                Web Developer / Designer
              </p>
            </div>
          </div>
        </header>

        {/* 自己紹介セクション */}
        <section className="bg-white rounded-lg shadow-lg p-8 mb-8">
          <h2 className="text-2xl font-bold text-gray-800 mb-4">
            自己紹介
          </h2>
          <p className="text-gray-700 leading-relaxed">
            こんにちは！Web開発を学んでいる山田太郎です。
            HTML、CSS、JavaScriptを使ったフロントエンド開発に興味があります。
            現在はReactとNext.jsを勉強中で、
            将来は自分のサービスを作りたいと考えています。
          </p>
        </section>

        {/* スキルセクション */}
        <section className="bg-white rounded-lg shadow-lg p-8 mb-8">
          <h2 className="text-2xl font-bold text-gray-800 mb-4">
            スキル
          </h2>
          <div className="grid grid-cols-2 md:grid-cols-3 gap-4">
            {['HTML', 'CSS', 'JavaScript', 'React', 'Next.js', 'Tailwind CSS'].map((skill) => (
              <div
                key={skill}
                className="bg-blue-50 rounded-lg p-4 text-center font-semibold text-blue-700"
              >
                {skill}
              </div>
            ))}
          </div>
        </section>

        {/* 趣味セクション */}
        <section className="bg-white rounded-lg shadow-lg p-8 mb-8">
          <h2 className="text-2xl font-bold text-gray-800 mb-4">
            趣味
          </h2>
          <ul className="space-y-2">
            <li className="flex items-center gap-2">
              <span className="text-blue-600">▪</span>
              <span className="text-gray-700">プログラミング</span>
            </li>
            <li className="flex items-center gap-2">
              <span className="text-blue-600">▪</span>
              <span className="text-gray-700">読書（技術書中心）</span>
            </li>
            <li className="flex items-center gap-2">
              <span className="text-blue-600">▪</span>
              <span className="text-gray-700">映画鑑賞</span>
            </li>
          </ul>
        </section>

        {/* 連絡先セクション（課題1の解答） */}
        <section className="bg-white rounded-lg shadow-lg p-8">
          <h2 className="text-2xl font-bold text-gray-800 mb-4">
            連絡先
          </h2>
          <div className="space-y-3">
            <div className="flex items-center gap-3">
              <span className="font-semibold text-gray-600 w-24">Email:</span>
              <a
                href="mailto:yamada@example.com"
                className="text-blue-600 hover:underline"
              >
                yamada@example.com
              </a>
            </div>
            <div className="flex items-center gap-3">
              <span className="font-semibold text-gray-600 w-24">GitHub:</span>
              <a
                href="https://github.com/yamada"
                target="_blank"
                rel="noopener noreferrer"
                className="text-blue-600 hover:underline"
              >
                github.com/yamada
              </a>
            </div>
            <div className="flex items-center gap-3">
              <span className="font-semibold text-gray-600 w-24">Twitter:</span>
              <a
                href="https://twitter.com/yamada"
                target="_blank"
                rel="noopener noreferrer"
                className="text-blue-600 hover:underline"
              >
                @yamada
              </a>
            </div>
          </div>
        </section>
      </div>
    </div>
  )
}
```

## カスタマイズのアイデア

1. **カラーテーマの変更**
   - `from-blue-50 to-indigo-100` を他の色に変更

2. **アイコンの追加**
   - React Iconsなどのライブラリを導入

3. **アニメーションの追加**
   - ホバー時のエフェクトを追加

4. **画像の追加**
   - プロフィール写真を実際の画像に変更

## レスポンシブ対応

このサンプルは以下のブレークポイントで対応しています：

- モバイル: デフォルト
- タブレット: 768px以上 (`md:` プレフィックス)
- デスクトップ: 最大幅 1024px

## 動作確認

```bash
npm run dev
```

ブラウザで `http://localhost:3000` を開いて確認してください。
