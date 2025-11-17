# 第2章: HTML & CSS

## 学習目標

この章では、HTMLとCSSの基礎を学び、レスポンシブな個人プロフィールページを作成します。

- HTMLの基本構造とセマンティックタグ
- CSSのセレクタとスタイリング
- Flexbox・Gridレイアウト
- レスポンシブデザインの実装
- Tailwind CSSの活用

**成果物**: 個人プロフィールページ

---

## 1. HTMLの基礎

### 1-1. HTMLの基本構造

HTMLは、Webページの構造を定義するマークアップ言語です。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ページタイトル</title>
</head>
<body>
  <!-- ここにコンテンツを記述 -->
</body>
</html>
```

**重要な要素**:
- `<!DOCTYPE html>`: HTML5であることを宣言
- `<html lang="ja">`: 言語を日本語に設定
- `<head>`: メタ情報（タイトル、文字コードなど）
- `<body>`: 表示されるコンテンツ

### 1-2. セマンティックHTML

意味のあるタグを使うことで、コードの可読性とSEOが向上します。

```html
<header>
  <nav><!-- ナビゲーション --></nav>
</header>

<main>
  <article>
    <h1>記事タイトル</h1>
    <section>
      <h2>セクションタイトル</h2>
      <p>本文...</p>
    </section>
  </article>
</main>

<footer>
  <p>&copy; 2025 Your Name</p>
</footer>
```

**よく使うセマンティックタグ**:
- `<header>`: ヘッダー
- `<nav>`: ナビゲーション
- `<main>`: メインコンテンツ
- `<article>`: 独立したコンテンツ
- `<section>`: セクション
- `<aside>`: サイドバー
- `<footer>`: フッター

### 1-3. よく使うHTMLタグ

#### テキスト関連

```html
<h1>見出し1（最も重要）</h1>
<h2>見出し2</h2>
<h3>見出し3</h3>
<p>段落</p>
<strong>太字（重要）</strong>
<em>斜体（強調）</em>
<a href="https://example.com">リンク</a>
```

#### リスト

```html
<!-- 順序なしリスト -->
<ul>
  <li>項目1</li>
  <li>項目2</li>
</ul>

<!-- 順序付きリスト -->
<ol>
  <li>ステップ1</li>
  <li>ステップ2</li>
</ol>
```

#### 画像

```html
<img src="/images/photo.jpg" alt="説明文" />
```

---

## 2. CSSの基礎

### 2-1. CSSの基本文法

CSSは、HTMLに見た目を与えるスタイルシート言語です。

```css
セレクタ {
  プロパティ: 値;
}
```

**例**:
```css
h1 {
  color: blue;
  font-size: 32px;
  font-weight: bold;
}
```

### 2-2. セレクタの種類

```css
/* 要素セレクタ */
p { color: black; }

/* クラスセレクタ */
.text-blue { color: blue; }

/* IDセレクタ */
#header { background: white; }

/* 子孫セレクタ */
.container p { margin: 10px; }

/* 直接の子要素 */
.container > p { padding: 5px; }

/* 疑似クラス */
a:hover { color: red; }
button:active { opacity: 0.8; }
```

### 2-3. ボックスモデル

すべてのHTML要素は「箱」として扱われます。

```
┌─────────────────────────┐
│      Margin（外側余白）     │
│  ┌───────────────────┐  │
│  │   Border（枠線）    │  │
│  │  ┌─────────────┐  │  │
│  │  │Padding（内側余白）│  │
│  │  │  ┌───────┐  │  │  │
│  │  │  │Content│  │  │  │
│  │  │  └───────┘  │  │  │
│  │  └─────────────┘  │  │
│  └───────────────────┘  │
└─────────────────────────┘
```

```css
.box {
  width: 200px;
  height: 100px;
  padding: 20px;      /* 内側余白 */
  border: 2px solid black; /* 枠線 */
  margin: 10px;       /* 外側余白 */
}
```

---

## 3. Flexboxレイアウト

Flexboxは、柔軟なレイアウトを実現する強力なツールです。

### 3-1. 基本的な使い方

```css
.container {
  display: flex;
  justify-content: center; /* 水平方向の配置 */
  align-items: center;     /* 垂直方向の配置 */
  gap: 20px;               /* 要素間の間隔 */
}
```

### 3-2. Flexboxの主要プロパティ

**親要素（Container）**:
```css
.flex-container {
  display: flex;
  flex-direction: row;    /* row | column | row-reverse | column-reverse */
  justify-content: center; /* flex-start | center | flex-end | space-between | space-around */
  align-items: center;    /* flex-start | center | flex-end | stretch */
  flex-wrap: wrap;        /* nowrap | wrap | wrap-reverse */
  gap: 10px;
}
```

**子要素（Item）**:
```css
.flex-item {
  flex-grow: 1;   /* 伸びる比率 */
  flex-shrink: 1; /* 縮む比率 */
  flex-basis: 200px; /* 基本サイズ */
}
```

> **📸 スクリーンショット**: Flexboxの動作イメージ図

---

## 4. Gridレイアウト

Grid は、2次元レイアウトに最適です。

```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3カラム */
  grid-gap: 20px;
}
```

**例**: カード型レイアウト
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 24px;
}
```

---

## 5. レスポンシブデザイン

### 5-1. メディアクエリ

画面サイズに応じてスタイルを変更します。

```css
/* モバイル: デフォルト */
.container {
  padding: 10px;
}

/* タブレット: 768px以上 */
@media (min-width: 768px) {
  .container {
    padding: 20px;
  }
}

/* デスクトップ: 1024px以上 */
@media (min-width: 1024px) {
  .container {
    padding: 40px;
    max-width: 1200px;
    margin: 0 auto;
  }
}
```

### 5-2. レスポンシブの基本原則

1. **モバイルファースト**: 小さい画面から設計
2. **相対単位を使う**: px ではなく rem, em, % を使用
3. **Flexbox/Gridを活用**: float は古い手法
4. **画像も可変に**: `max-width: 100%`

---

## 6. Tailwind CSSの活用

Next.jsプロジェクトでは、Tailwind CSSが標準で使えます。

### 6-1. Tailwind CSSとは

ユーティリティファーストのCSSフレームワーク。クラス名でスタイルを指定します。

```tsx
<div className="flex items-center justify-center min-h-screen bg-gray-100">
  <h1 className="text-4xl font-bold text-blue-600">
    Hello Tailwind!
  </h1>
</div>
```

### 6-2. よく使うTailwindクラス

#### レイアウト
```
flex            - display: flex
grid            - display: grid
block           - display: block
hidden          - display: none
```

#### 間隔
```
p-4             - padding: 1rem
px-6            - padding-left/right: 1.5rem
mt-8            - margin-top: 2rem
gap-4           - gap: 1rem
```

#### サイズ
```
w-full          - width: 100%
h-screen        - height: 100vh
max-w-4xl       - max-width: 56rem
```

#### テキスト
```
text-xl         - font-size: 1.25rem
font-bold       - font-weight: 700
text-center     - text-align: center
text-blue-600   - color: blue
```

#### 背景・枠線
```
bg-white        - background: white
border          - border: 1px solid
rounded-lg      - border-radius: 0.5rem
shadow-md       - box-shadow
```

#### レスポンシブ
```
md:flex         - 768px以上で flex
lg:grid-cols-3  - 1024px以上で 3カラム
```

---

## 7. 個人プロフィールページを作ろう

### 7-1. プロジェクトのセットアップ

```bash
cd samples/02_html-css
npx create-next-app@latest profile-page
cd profile-page
npm run dev
```

### 7-2. プロフィールページの実装

`src/app/page.tsx` を以下のように編集します：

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
        <section className="bg-white rounded-lg shadow-lg p-8">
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
      </div>
    </div>
  )
}
```

> **📸 スクリーンショット**: 完成したプロフィールページ

---

## ミニ課題

### 課題1: 連絡先セクションを追加

プロフィールページに連絡先セクションを追加してください。

**要件**:
- メールアドレス
- GitHub URL
- Twitter/X URL

<details>
<summary>解答例</summary>

```tsx
{/* 連絡先セクション */}
<section className="bg-white rounded-lg shadow-lg p-8 mt-8">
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
```

</details>

### 課題2: ダークモード対応

背景とカードの色をダークテーマに変更してみましょう。

**ヒント**: Tailwindの `dark:` プレフィックスを使います。

<details>
<summary>解答例</summary>

```tsx
<div className="min-h-screen bg-gradient-to-br from-gray-900 to-gray-800 py-12 px-4">
  <section className="bg-gray-800 rounded-lg shadow-lg p-8 mb-8">
    <h2 className="text-2xl font-bold text-white mb-4">
      自己紹介
    </h2>
    <p className="text-gray-300 leading-relaxed">
      ...
    </p>
  </section>
</div>
```

</details>

---

## よくあるエラーと解決策

### エラー1: Tailwindのクラスが効かない

**原因**: Tailwind CSSの設定が正しくない

**解決策**:
1. `tailwind.config.ts` でパスが正しいか確認
```ts
content: [
  "./src/**/*.{js,ts,jsx,tsx,mdx}",
],
```
2. `globals.css` に以下が含まれているか確認
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### エラー2: レイアウトが崩れる

**原因**: Flexbox/Gridの設定ミス

**解決策**:
- ブラウザの開発者ツールでレイアウトを確認
- `display: flex` や `display: grid` が親要素に設定されているか確認

### エラー3: レスポンシブが動作しない

**原因**: メタタグが不足

**解決策**:
`app/layout.tsx` の `<head>` に以下を追加:
```tsx
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

### エラー4: 画像が表示されない

**原因**: Next.jsの画像最適化の設定

**解決策**:
```tsx
import Image from 'next/image'

<Image
  src="/images/photo.jpg"
  alt="プロフィール写真"
  width={128}
  height={128}
/>
```

---

## まとめ

この章では以下のことを学びました：

- ✅ HTMLのセマンティックタグ
- ✅ CSSの基本とボックスモデル
- ✅ Flexbox・Gridレイアウト
- ✅ レスポンシブデザイン
- ✅ Tailwind CSSの活用
- ✅ 個人プロフィールページの作成

次の章では、JavaScriptを使った動的なUIについて学びます。

---

## 参考リンク

- [MDN HTML リファレンス](https://developer.mozilla.org/ja/docs/Web/HTML)
- [MDN CSS リファレンス](https://developer.mozilla.org/ja/docs/Web/CSS)
- [Flexbox完全ガイド](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Tailwind CSS公式ドキュメント](https://tailwindcss.com/docs)
