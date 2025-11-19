# 第13章: パフォーマンス最適化

## 学習目標

この章では、Webサイトのパフォーマンスを最適化し、ユーザーに高速で快適な体験を提供する方法を学びます。

- なぜパフォーマンスが重要なのかを深く理解する
- Core Web Vitals（LCP・FID・CLS）を理解する
- 画像の最適化手法を習得する
- コード分割とLazy Loadingを実装する
- キャッシュ戦略を理解する
- パフォーマンス測定ツールを使いこなす
- React固有の最適化テクニックを学ぶ

---

## 0. なぜパフォーマンスが重要なのか

### 0-1. 遅いサイトは離脱される

**衝撃的な事実**:

- **3秒**: ページの読み込みに3秒以上かかると、**53%のユーザーが離脱する**（Googleの調査）
- **0.1秒**: 表示が0.1秒遅くなるだけで、**売上が1%減少する**（Amazonの調査）
- **2秒**: ページ速度が1秒から3秒になると、**直帰率が32%増加する**

**実例**:

```
【ユーザーAの体験】
サイトA: 読み込み 1秒 → 快適！ → 記事を読む → 購入
サイトB: 読み込み 5秒 → イライラ → 離脱 → 二度と来ない

結果: サイトAは売上UP、サイトBは機会損失
```

### 0-2. パフォーマンスはUXの一部

**パフォーマンスは機能ではなく、ユーザー体験そのもの**です。

**具体例**:

```
【悪いUX】
1. リンクをクリック
2. 3秒待つ（何も表示されない）
3. やっとページが表示
4. 画像が徐々に読み込まれてレイアウトが崩れる
5. ボタンをクリックしようとしたら位置がずれる
6. 誤クリック → イライラ

【良いUX】
1. リンクをクリック
2. 即座にローディング表示
3. 0.5秒でメインコンテンツが表示
4. 画像がスムーズに読み込まれる
5. レイアウトが安定している
6. ボタンが即座に反応
7. 快適！
```

### 0-3. パフォーマンスの影響範囲

**1. ユーザー体験**

- 待ち時間が短い → ストレスが少ない
- スムーズな操作 → 満足度UP
- モバイルでも快適 → 幅広いユーザーに対応

**2. ビジネス指標**

- コンバージョン率UP（購入・登録が増える）
- 直帰率DOWN（ユーザーが留まる）
- リピート率UP（また来たくなる）

**3. SEO（検索順位）**

- Googleはページ速度を検索ランキングの要素にしている
- 遅いサイトは検索結果で不利になる
- Core Web Vitalsが重要指標に

**4. コスト**

- データ転送量が減る → サーバーコスト削減
- ユーザーのデータ通信量が減る → モバイルユーザーに優しい

### 0-4. パフォーマンス最適化の誤解

**誤解1: 「完璧に最適化する必要がある」**

- ❌ すべてを完璧にする必要はない
- ✅ **ユーザーが気づく部分を優先**する（80/20の法則）

**誤解2: 「最初から最適化すべき」**

- ❌ 早すぎる最適化は悪（時間の無駄になる）
- ✅ **まず動くものを作り、測定してから最適化**する

**誤解3: 「デザインを犠牲にする必要がある」**

- ❌ 美しいデザインとパフォーマンスは両立できる
- ✅ **適切な手法を使えば、両方実現できる**

### 0-5. パフォーマンス最適化のプロセス

```
1. 測定（Measure）
   ↓ どこが遅いか特定する
2. 分析（Analyze）
   ↓ なぜ遅いか理解する
3. 最適化（Optimize）
   ↓ 改善策を実装する
4. 検証（Verify）
   ↓ 効果を確認する
   ↓
   1に戻る（継続的改善）
```

**重要**: 測定せずに最適化しない！「なんとなく遅い気がする」ではなく、**データに基づいて判断**する。

---

## 1. Core Web Vitals を理解しよう

### 1-1. Core Web Vitals とは

**Core Web Vitals**: Googleが定義した、Webページのユーザー体験を測る3つの重要指標

```
┌─────────────────────────────────────────┐
│ Core Web Vitals                         │
├─────────────────────────────────────────┤
│ 1. LCP - 読み込み速度                    │
│ 2. INP - インタラクティブ性（旧FID）      │
│ 3. CLS - 視覚的安定性                    │
└─────────────────────────────────────────┘
```

### 1-2. LCP (Largest Contentful Paint)

**何を測る？**: ページの**メインコンテンツが表示されるまでの時間**

**具体的には**:

- 最も大きな画像が表示されるタイミング
- または、最も大きなテキストブロックが表示されるタイミング

**目標値**:

- ✅ **良い**: 2.5秒以下
- ⚠️ **改善が必要**: 2.5〜4.0秒
- ❌ **悪い**: 4.0秒以上

**イメージ**:

```
ユーザー視点:
0秒:   リンククリック
│
1秒:   白い画面（まだ何も見えない...）
│
2秒:   ヘッダーが表示
│
2.5秒: メイン画像が表示 ← LCP！「やっと見えた！」
│
3秒:   フッターなど細部が読み込まれる
```

**LCPを改善する方法**:

**1. 画像を最適化**

```typescript
// ❌ 悪い例: 巨大な画像をそのまま使用
<img src="/huge-image.jpg" width="800" height="600" />
// → 5MBの画像が読み込まれる → LCP 遅い

// ✅ 良い例: Next.jsのImageコンポーネント
import Image from 'next/image';
<Image
  src="/huge-image.jpg"
  width={800}
  height={600}
  priority // LCP対象の画像には必須
  alt="メイン画像"
/>
// → 自動で最適化、適切なサイズで配信 → LCP 速い
```

**2. サーバーレスポンスを速くする**

```typescript
// ❌ 悪い例: 遅いデータフェッチ
export default async function Page() {
  await new Promise(resolve => setTimeout(resolve, 3000)); // 3秒待つ
  return <div>コンテンツ</div>;
}

// ✅ 良い例: 効率的なデータフェッチ
export default async function Page() {
  const data = await fetch('https://api.example.com/data', {
    next: { revalidate: 3600 } // 1時間キャッシュ
  });
  return <div>コンテンツ</div>;
}
```

**3. レンダリングブロックを排除**

```html
<!-- ❌ 悪い例: headでJSを読み込む -->
<head>
  <script src="/large-library.js"></script> <!-- ブロックする！ -->
</head>

<!-- ✅ 良い例: defer を使う -->
<head>
  <script src="/large-library.js" defer></script> <!-- ブロックしない -->
</head>
```

### 1-3. INP (Interaction to Next Paint) / FID (First Input Delay)

**何を測る？**: ユーザーが操作してから、**画面が反応するまでの時間**

**具体的には**:

- ボタンをクリックしてから、視覚的なフィードバックが表示されるまで
- キーボードを押してから、入力が反映されるまで

**目標値（INP）**:

- ✅ **良い**: 200ms以下
- ⚠️ **改善が必要**: 200〜500ms
- ❌ **悪い**: 500ms以上

**ユーザー体験**:

```
【悪い例（INP 600ms）】
ボタンをクリック
 ↓
0.6秒待つ（何も起こらない...もう一回クリック？）
 ↓
やっと反応 ← 遅い！

【良い例（INP 100ms）】
ボタンをクリック
 ↓
即座に反応（ボタンの色が変わる、ローディング表示）← 快適！
```

**INPを改善する方法**:

**1. 重い処理を遅延させる**

```typescript
'use client';

import { useState } from 'react';

// ❌ 悪い例: クリック時に重い処理
function BadExample() {
  const handleClick = () => {
    // 重い計算（500ms かかる）
    const result = heavyCalculation();
    setData(result);
  };

  return <button onClick={handleClick}>計算</button>;
}

// ✅ 良い例: 即座にフィードバック、処理は非同期
function GoodExample() {
  const [loading, setLoading] = useState(false);

  const handleClick = async () => {
    setLoading(true); // 即座にUIを更新
    await new Promise(resolve => setTimeout(resolve, 0)); // 次のフレームへ
    const result = heavyCalculation();
    setData(result);
    setLoading(false);
  };

  return (
    <button onClick={handleClick} disabled={loading}>
      {loading ? '計算中...' : '計算'}
    </button>
  );
}
```

**2. コードを分割する**

```typescript
// ❌ 悪い例: 全てのコンポーネントを最初に読み込む
import HeavyChart from './HeavyChart';
import HeavyMap from './HeavyMap';
import HeavyEditor from './HeavyEditor';

// ✅ 良い例: 必要な時だけ読み込む
import dynamic from 'next/dynamic';

const HeavyChart = dynamic(() => import('./HeavyChart'), {
  loading: () => <p>読み込み中...</p>
});
```

**3. メインスレッドをブロックしない**

```typescript
// ❌ 悪い例: メインスレッドで重い処理
function processData() {
  for (let i = 0; i < 1000000; i++) {
    // 重い処理（UIがフリーズする）
  }
}

// ✅ 良い例: Web Workerで処理
const worker = new Worker('/worker.js');
worker.postMessage(data);
worker.onmessage = (e) => {
  // UIはフリーズしない
};
```

### 1-4. CLS (Cumulative Layout Shift)

**何を測る？**: ページの**視覚的な安定性**（レイアウトのズレ）

**問題の例**:

```
【悪いCLS】
1. 記事を読み始める
2. 突然上に画像が読み込まれる
3. テキストが下にずれる
4. 読んでいた場所を見失う ← イライラ！

または

1. 「購入」ボタンをクリックしようとする
2. その瞬間、上に広告が表示される
3. ボタンが下にずれる
4. 広告をクリックしてしまう ← 最悪！
```

**目標値**:

- ✅ **良い**: 0.1以下
- ⚠️ **改善が必要**: 0.1〜0.25
- ❌ **悪い**: 0.25以上

**CLSを改善する方法**:

**1. 画像に必ずwidth/heightを指定**

```typescript
// ❌ 悪い例: サイズ指定なし
<img src="/photo.jpg" alt="写真" />
// → 画像読み込み後にレイアウトがずれる

// ✅ 良い例: サイズを明示
<img src="/photo.jpg" alt="写真" width="800" height="600" />
// → 最初から場所を確保、ずれない

// ✅ さらに良い例: Next.js Image
import Image from 'next/image';
<Image src="/photo.jpg" alt="写真" width={800} height={600} />
```

**2. フォントの読み込みを最適化**

```typescript
// ❌ 悪い例: カスタムフォントで FOIT/FOUT が発生
<link href="https://fonts.googleapis.com/css2?family=Roboto" rel="stylesheet" />
// → フォント読み込み中にテキストが見えない/ずれる

// ✅ 良い例: Next.js Font Optimization
import { Inter } from 'next/font/google';

const inter = Inter({ subsets: ['latin'] });

export default function Layout({ children }) {
  return (
    <html lang="ja" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
// → フォントが最適化され、FOIT/FOUT が発生しない
```

**3. 動的コンテンツに場所を確保**

```typescript
// ❌ 悪い例: 広告やバナーが突然表示されてずれる
<div>
  <h1>記事タイトル</h1>
  {showBanner && <Banner />} {/* 突然表示される */}
  <p>本文...</p>
</div>

// ✅ 良い例: 最初から場所を確保
<div>
  <h1>記事タイトル</h1>
  <div style={{ minHeight: '100px' }}> {/* 場所を確保 */}
    {showBanner && <Banner />}
  </div>
  <p>本文...</p>
</div>
```

**4. アニメーションはtransform/opacityのみ**

```css
/* ❌ 悪い例: top/left を変更（レイアウトシフトを引き起こす） */
.box {
  position: relative;
  transition: top 0.3s;
}
.box:hover {
  top: 10px; /* レイアウトが変わる */
}

/* ✅ 良い例: transform を使用（レイアウトに影響しない） */
.box {
  transition: transform 0.3s;
}
.box:hover {
  transform: translateY(10px); /* レイアウトは変わらない */
}
```

---

## 2. 画像の最適化

### 2-1. なぜ画像の最適化が重要なのか

**衝撃的な事実**:

- Webページの**データ量の50%以上が画像**
- 最適化されていない画像1枚で、ページ全体が遅くなる

**例**:

```
【最適化前】
トップページ: 5MB
├─ HTML/CSS/JS: 500KB
└─ 画像: 4.5MB ← 90%が画像！

読み込み時間: 4G回線で 8秒

【最適化後】
トップページ: 800KB
├─ HTML/CSS/JS: 500KB
└─ 画像: 300KB ← 94%削減！

読み込み時間: 4G回線で 1.5秒
```

### 2-2. Next.js の Image コンポーネント

**Next.jsの Image コンポーネントは自動で最適化してくれる魔法のツール**です。

**何をしてくれるのか**:

1. **自動でフォーマット変換**: JPG → WebP/AVIF（最大90%圧縮）
2. **自動でリサイズ**: 必要なサイズだけ配信
3. **遅延読み込み**: 画面に表示されるまで読み込まない
4. **レスポンシブ対応**: デバイスに合わせたサイズ

**基本的な使い方**:

```typescript
import Image from 'next/image';

export default function MyImage() {
  return (
    <Image
      src="/photo.jpg"
      alt="写真の説明"
      width={800}
      height={600}
      // これだけで自動最適化！
    />
  );
}
```

**LCP対象の画像には priority を指定**:

```typescript
<Image
  src="/hero.jpg"
  alt="メイン画像"
  width={1200}
  height={600}
  priority // ファーストビューの画像には必須
/>
```

**レスポンシブ画像**:

```typescript
<Image
  src="/photo.jpg"
  alt="写真"
  fill // 親要素のサイズに合わせる
  style={{ objectFit: 'cover' }}
  sizes="(max-width: 768px) 100vw, 50vw" // 画面サイズごとに適切なサイズを配信
/>
```

### 2-3. 外部画像の最適化

**next.config.js で外部ドメインを許可**:

```javascript
// next.config.js
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'example.com',
      },
    ],
  },
}
```

```typescript
<Image
  src="https://example.com/photo.jpg"
  alt="外部画像"
  width={800}
  height={600}
/>
```

### 2-4. 画像フォーマットの選び方

| フォーマット | 用途 | ファイルサイズ | 透過 | アニメーション |
|------------|------|--------------|------|--------------|
| **AVIF** | 写真（最新） | 最小 | ✅ | ✅ |
| **WebP** | 写真（主流） | 小 | ✅ | ✅ |
| **JPEG** | 写真（従来） | 中 | ❌ | ❌ |
| **PNG** | イラスト、ロゴ | 大 | ✅ | ❌ |
| **SVG** | アイコン、ロゴ | 非常に小 | ✅ | ✅ |

**Next.jsは自動で最適なフォーマットを選択してくれます！**

---

## 3. コード分割と Lazy Loading

### 3-1. なぜコード分割が必要なのか

**問題**: すべてのJavaScriptを最初に読み込むと遅い

```
【コード分割なし】
初回アクセス:
├─ ホーム画面のコード (100KB)
├─ 管理画面のコード (500KB) ← 使わないのに読み込む
├─ グラフ描画ライブラリ (300KB) ← 使わないのに読み込む
└─ 地図表示ライブラリ (400KB) ← 使わないのに読み込む
合計: 1.3MB → 初回表示が遅い

【コード分割あり】
初回アクセス:
└─ ホーム画面のコード (100KB) ← これだけ！
合計: 100KB → 初回表示が速い

管理画面にアクセスした時:
└─ 管理画面のコード (500KB) ← 必要な時だけ読み込む
```

### 3-2. Dynamic Import（動的インポート）

**Next.js の dynamic を使う**:

```typescript
// ❌ 悪い例: 全て最初に読み込む
import HeavyComponent from './HeavyComponent';

export default function Page() {
  return <HeavyComponent />;
}
// → ページを開く時に HeavyComponent も読み込む

// ✅ 良い例: 必要な時だけ読み込む
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <p>読み込み中...</p>,
  ssr: false, // サーバー側では読み込まない
});

export default function Page() {
  return <HeavyComponent />;
}
// → ページを開いた後、非同期で HeavyComponent を読み込む
```

### 3-3. 実践例: モーダルの遅延読み込み

```typescript
'use client';

import { useState } from 'react';
import dynamic from 'next/dynamic';

// モーダルは開くまで読み込まない
const Modal = dynamic(() => import('./Modal'), {
  loading: () => <div>モーダルを読み込んでいます...</div>
});

export default function Page() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen(true)}>
        モーダルを開く
      </button>

      {/* ボタンをクリックした時だけモーダルのコードを読み込む */}
      {isOpen && <Modal onClose={() => setIsOpen(false)} />}
    </div>
  );
}
```

### 3-4. ライブラリの遅延読み込み

**例: Chart.jsを使ったグラフ**

```typescript
'use client';

import { useState } from 'react';
import dynamic from 'next/dynamic';

// Chart.js（巨大なライブラリ）は使う時だけ読み込む
const Chart = dynamic(() => import('react-chartjs-2').then(mod => mod.Line), {
  loading: () => <p>グラフを読み込んでいます...</p>,
  ssr: false,
});

export default function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <h1>ダッシュボード</h1>
      <button onClick={() => setShowChart(true)}>
        グラフを表示
      </button>

      {showChart && <Chart data={chartData} />}
    </div>
  );
}
```

---

## 4. React のパフォーマンス最適化

### 4-1. 不要な再レンダリングを防ぐ

**React.memo**: コンポーネントのメモ化

```typescript
// ❌ 悪い例: 親が再レンダリングされると、子も毎回再レンダリング
function ChildComponent({ name }: { name: string }) {
  console.log('ChildComponent レンダリング');
  return <div>{name}</div>;
}

function ParentComponent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>カウント: {count}</button>
      <ChildComponent name="太郎" /> {/* countが変わるたびに再レンダリング */}
    </div>
  );
}

// ✅ 良い例: propsが変わらなければ再レンダリングしない
import { memo } from 'react';

const ChildComponent = memo(function ChildComponent({ name }: { name: string }) {
  console.log('ChildComponent レンダリング');
  return <div>{name}</div>;
});

function ParentComponent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>カウント: {count}</button>
      <ChildComponent name="太郎" /> {/* countが変わっても再レンダリングしない！ */}
    </div>
  );
}
```

### 4-2. useMemo: 重い計算のメモ化

```typescript
import { useState, useMemo } from 'react';

function ExpensiveComponent({ items }: { items: number[] }) {
  const [filter, setFilter] = useState('');

  // ❌ 悪い例: 毎回計算する
  const total = items.reduce((sum, item) => sum + item, 0);
  const average = total / items.length;
  const max = Math.max(...items);
  // → 親が再レンダリングされるたびに計算される

  // ✅ 良い例: items が変わった時だけ計算
  const stats = useMemo(() => {
    console.log('統計を計算中...');
    const total = items.reduce((sum, item) => sum + item, 0);
    const average = total / items.length;
    const max = Math.max(...items);
    return { total, average, max };
  }, [items]); // items が変わった時だけ再計算

  return (
    <div>
      <input value={filter} onChange={e => setFilter(e.target.value)} />
      <p>合計: {stats.total}</p>
      <p>平均: {stats.average}</p>
      <p>最大: {stats.max}</p>
    </div>
  );
}
```

### 4-3. useCallback: 関数のメモ化

```typescript
import { useState, useCallback, memo } from 'react';

// 子コンポーネント（メモ化されている）
const Button = memo(function Button({ onClick, children }: any) {
  console.log('Button レンダリング');
  return <button onClick={onClick}>{children}</button>;
});

function ParentComponent() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState('');

  // ❌ 悪い例: 毎回新しい関数が作られる
  const handleClick = () => {
    console.log('クリックされました');
  };
  // → 親が再レンダリングされると Button も再レンダリング

  // ✅ 良い例: 関数をメモ化
  const handleClick = useCallback(() => {
    console.log('クリックされました');
  }, []); // 依存配列が空 = 一度だけ作成
  // → 親が再レンダリングされても Button は再レンダリングされない

  return (
    <div>
      <input value={text} onChange={e => setText(e.target.value)} />
      <p>カウント: {count}</p>
      <Button onClick={handleClick}>クリック</Button>
    </div>
  );
}
```

### 4-4. リストの最適化: key の正しい使い方

```typescript
// ❌ 悪い例: index を key にする
{items.map((item, index) => (
  <div key={index}>{item.name}</div>
))}
// → 項目を削除/追加すると、全てが再レンダリングされる

// ✅ 良い例: 一意のIDを key にする
{items.map((item) => (
  <div key={item.id}>{item.name}</div>
))}
// → 変更された項目だけが再レンダリングされる
```

---

## 5. キャッシュ戦略

### 5-1. Next.js のキャッシュ

**Next.jsは複数のレイヤーでキャッシュを行います**:

```
┌────────────────────────────────────┐
│ 1. Full Route Cache（ビルド時）    │ ← 最速
├────────────────────────────────────┤
│ 2. Router Cache（クライアント）     │
├────────────────────────────────────┤
│ 3. Data Cache（fetch）             │
├────────────────────────────────────┤
│ 4. Request Memoization（リクエスト内）│
└────────────────────────────────────┘
```

### 5-2. fetch のキャッシュ

```typescript
// ❌ キャッシュなし（毎回APIを呼ぶ）
const data = await fetch('https://api.example.com/data', {
  cache: 'no-store'
});

// ✅ 永続的にキャッシュ（ビルド時に1回だけ）
const data = await fetch('https://api.example.com/data', {
  cache: 'force-cache'
});

// ✅ 時間ベースのキャッシュ（1時間ごとに更新）
const data = await fetch('https://api.example.com/data', {
  next: { revalidate: 3600 } // 3600秒 = 1時間
});
```

### 5-3. ブラウザキャッシュ

**静的アセット（画像、CSS、JS）のキャッシュ**:

```javascript
// next.config.js
module.exports = {
  async headers() {
    return [
      {
        source: '/images/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable',
            // 1年間キャッシュ
          },
        ],
      },
    ];
  },
};
```

---

## 6. パフォーマンス測定ツール

### 6-1. Lighthouse

**Lighthouse**: Googleが提供する、Webパフォーマンスを総合的に評価するツール

**使い方**:

1. Chrome DevTools を開く（F12）
2. 「Lighthouse」タブをクリック
3. 「レポートを生成」をクリック

**スコアの読み方**:

```
Performance: 95/100 ← パフォーマンススコア
├─ First Contentful Paint: 0.8s
├─ Largest Contentful Paint: 1.2s ← LCP
├─ Total Blocking Time: 50ms
├─ Cumulative Layout Shift: 0.05 ← CLS
└─ Speed Index: 1.5s
```

### 6-2. PageSpeed Insights

**PageSpeed Insights**: 実際のユーザーデータに基づく分析

URL: https://pagespeed.web.dev/

**使い方**:

1. URLを入力
2. 「分析」をクリック
3. モバイル/デスクトップのスコアを確認

**重要**: Lighthouseはラボデータ、PageSpeed Insightsはフィールドデータ（実際のユーザー）

### 6-3. Chrome DevTools Performance タブ

**詳細なパフォーマンス分析**:

1. Chrome DevTools を開く
2. 「Performance」タブをクリック
3. 録画ボタンを押す
4. ページを操作
5. 停止ボタンを押す

**見るべきポイント**:

- **FPS**: 60FPS を維持しているか
- **CPU**: 黄色い部分（スクリプト実行）が長すぎないか
- **Network**: どのファイルが重いか

---

## 7. 実践的な最適化チェックリスト

### 7-1. 画像

- [ ] 全ての画像に `width` と `height` を指定
- [ ] LCP対象の画像に `priority` を指定
- [ ] `next/image` を使用
- [ ] 画像を WebP/AVIF 形式で配信
- [ ] 不要な高解像度画像を使用していない

### 7-2. JavaScript

- [ ] 未使用のコードを削除
- [ ] 重いライブラリを `dynamic` で遅延読み込み
- [ ] `React.memo` で不要な再レンダリングを防ぐ
- [ ] `useMemo` / `useCallback` で重い計算をメモ化
- [ ] 本番ビルドで圧縮されている

### 7-3. CSS

- [ ] 未使用のCSSを削除
- [ ] クリティカルCSSをインライン化
- [ ] アニメーションは `transform` と `opacity` のみ使用

### 7-4. フォント

- [ ] `next/font` を使用
- [ ] `font-display: swap` を設定
- [ ] 必要なフォントウェイトのみ読み込む

### 7-5. ネットワーク

- [ ] CDN を使用（Vercel は自動）
- [ ] fetch に適切なキャッシュ設定
- [ ] 不要なAPIコールを削減

### 7-6. Core Web Vitals

- [ ] LCP < 2.5秒
- [ ] INP < 200ms
- [ ] CLS < 0.1

---

## まとめ

この章では、Webパフォーマンス最適化の基礎を学びました。

**重要なポイント**:

1. **パフォーマンスはUX**: 速いサイトは、ユーザーに愛される
2. **測定が第一**: データに基づいて最適化する
3. **Core Web Vitals**: LCP・INP・CLSを意識する
4. **画像の最適化**: `next/image` を活用する
5. **コード分割**: 必要なコードだけ読み込む
6. **React最適化**: `memo`、`useMemo`、`useCallback` を適切に使う
7. **継続的改善**: 一度最適化したら終わりではなく、定期的に測定・改善

次の章では、Webサイトのセキュリティ基礎について学び、安全なWebアプリケーションを構築する方法を習得します。

## この章で習得すべきスキル

学習を完了したら、以下の項目をチェックしてください:

### 基礎知識の理解
- [ ] なぜパフォーマンスが重要なのかを説明できる
- [ ] パフォーマンスがビジネスに与える影響を理解している
- [ ] 「測定→分析→最適化→検証」のサイクルを理解している
- [ ] 早すぎる最適化のリスクを理解している

### Core Web Vitals
- [ ] LCP（Largest Contentful Paint）を理解している
- [ ] INP（Interaction to Next Paint）を理解している
- [ ] CLS（Cumulative Layout Shift）を理解している
- [ ] 各指標の目標値を知っている
- [ ] Core Web VitalsがSEOに影響することを理解している

### 画像の最適化
- [ ] `next/image` の基本的な使い方を理解している
- [ ] `priority` プロップの使い方を知っている
- [ ] `fill` と `sizes` を使ったレスポンシブ画像を実装できる
- [ ] WebP/AVIFフォーマットの利点を理解している
- [ ] 画像がLCPに与える影響を理解している

### コード分割
- [ ] コード分割の必要性を理解している
- [ ] `dynamic` import を使ってコンポーネントを遅延読み込みできる
- [ ] 重いライブラリを適切に遅延読み込みできる
- [ ] `ssr: false` オプションの意味を理解している

### React の最適化
- [ ] `React.memo` を使って不要な再レンダリングを防げる
- [ ] `useMemo` で重い計算をメモ化できる
- [ ] `useCallback` で関数をメモ化できる
- [ ] リストに適切な `key` を設定できる
- [ ] 再レンダリングがパフォーマンスに与える影響を理解している

### キャッシュ
- [ ] Next.js のキャッシュレイヤーを理解している
- [ ] `fetch` のキャッシュオプションを使い分けられる
- [ ] `revalidate` でキャッシュの有効期限を設定できる
- [ ] ブラウザキャッシュの仕組みを理解している

### 測定ツール
- [ ] Lighthouse を使ってパフォーマンスを測定できる
- [ ] PageSpeed Insights でスコアを確認できる
- [ ] Chrome DevTools の Performance タブを使える
- [ ] パフォーマンスレポートを読んで問題を特定できる

### CSS とアニメーション
- [ ] `transform` と `opacity` がパフォーマンスに優れていることを理解している
- [ ] レイアウトシフトを引き起こすプロパティを知っている
- [ ] `will-change` の使い方を理解している

### フォントの最適化
- [ ] `next/font` を使ってフォントを最適化できる
- [ ] `font-display: swap` の効果を理解している
- [ ] FOIT/FOUT の問題を理解している

### 実践スキル
- [ ] 自分のサイトのパフォーマンスを測定できる
- [ ] Lighthouse のレポートから改善点を見つけられる
- [ ] 画像を最適化してLCPを改善できる
- [ ] 不要な再レンダリングを特定して修正できる

### 次のステップへの準備
- [ ] パフォーマンスとセキュリティの関係を理解している
- [ ] より高度な最適化手法（Service Worker、PWAなど）に興味がある
- [ ] 継続的なパフォーマンス監視の重要性を理解している

## 参考リンク

- [Web Vitals](https://web.dev/vitals/)
- [Next.js Image Optimization](https://nextjs.org/docs/app/building-your-application/optimizing/images)
- [Next.js Performance](https://nextjs.org/docs/app/building-your-application/optimizing)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [React Performance Optimization](https://react.dev/learn/render-and-commit)
