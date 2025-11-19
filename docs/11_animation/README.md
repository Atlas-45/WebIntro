# 第11章: アニメーションとインタラクション

## 学習目標

この章では、Webサイトにアニメーションとインタラクションを追加する方法を学びます。

- **なぜアニメーションがUXを向上させるのかを理解する**
- **CSSアニメーションとJavaScriptアニメーションの使い分けを理解する**
- **requestAnimationFrameの仕組みを深く理解する**
- CSSアニメーションの基礎
- Framer Motionによる高度なアニメーション
- スクロールアニメーション
- インタラクティブなUI要素の実装

**成果物**: アニメーション豊富なランディングページ

---

## 0. アニメーションの本質

### 0-1. なぜアニメーションが必要なのか

**人間の知覚とアニメーション**:

人間の脳は「動き」に非常に敏感です：

```
静止画像:
  ┌─────┐
  │     │  → 脳: 「ただの四角」
  └─────┘

動く画像:
  ┌─────┐   ┌─────┐   ┌─────┐
  │     │→  │  →  │→  │     │→
  └─────┘   └─────┘   └─────┘
  → 脳: 「何か起こっている！注目！」
```

**アニメーションの効果**:

1. **注意を引く**: 動きは自然と目を惹く
2. **状態の変化を伝える**: 何が変わったかを直感的に理解
3. **フィードバック**: ユーザーの操作が受け付けられたことを示す
4. **楽しさ**: 操作が楽しくなる

**例：ボタンをクリックした時**

```
アニメーションなし:
クリック → 即座に画面遷移
→ 「何が起こった？」混乱

アニメーションあり:
クリック → ボタンが押し込まれる → 徐々にフェードアウト → 新しい画面がフェードイン
→ 「なるほど、次の画面に移ったんだ」理解
```

### 0-2. アニメーションの種類と原理

**1. CSSアニメーション**

ブラウザが最適化している方法です：

```css
.box {
  transition: transform 0.3s ease;
}

.box:hover {
  transform: scale(1.1);
}
```

**仕組み**:
```
1. ブラウザが transition プロパティを検知
   ↓
2. プロパティの変化を監視
   ↓
3. 変化があったら、中間の状態を自動計算
   ↓
4. GPUで高速に描画（ハードウェアアクセラレーション）
```

**2. JavaScriptアニメーション**

より複雑な制御が可能です：

```javascript
function animate() {
  position += velocity;
  element.style.left = position + 'px';
  requestAnimationFrame(animate);
}
```

**仕組み**:
```
1. JavaScriptで値を計算
   ↓
2. DOMのスタイルを変更
   ↓
3. ブラウザが再描画
   ↓
4. 次のフレームで繰り返し
```

**3. Web Animations API**

JavaScriptで書けるが、CSSと同じ最適化が効く：

```javascript
element.animate([
  { transform: 'scale(1)' },
  { transform: 'scale(1.5)' }
], {
  duration: 1000,
  iterations: Infinity
});
```

### 0-3. 60 FPSの重要性

**FPS（Frames Per Second）**:

人間の目は、約60fpsでアニメーションが滑らかに見えます。

```
60 fps = 1秒に60枚の画像
1フレーム = 約16.67ミリ秒

16.67ms以内に：
1. JavaScriptを実行
2. スタイルを計算
3. レイアウトを計算
4. 描画

→ これを超えると「カクつき」が発生
```

**パフォーマンスの例**:

```
良いアニメーション（60fps）:
Frame: 1   2   3   4   5   6
Time:  0  16  33  50  67  83 (ms)
      ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀ 滑らか

悪いアニメーション（30fps）:
Frame: 1       2       3
Time:  0      33      67 (ms)
      ▀▀  ▀▀  ▀▀ カクカク
```

### 0-4. requestAnimationFrame vs setInterval

**なぜ requestAnimationFrame なのか**:

```javascript
// ❌ setInterval - 非推奨
setInterval(() => {
  element.style.left = position++ + 'px';
}, 16); // 16msごと

問題点:
1. ブラウザのリフレッシュレートと同期しない
   → ズレが生じてカクつく
2. タブが非表示でも実行し続ける
   → バッテリー消費
3. 複数のsetIntervalが競合
   → パフォーマンス低下
```

```javascript
// ✅ requestAnimationFrame - 推奨
function animate() {
  element.style.left = position++ + 'px';
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);

利点:
1. ブラウザのリフレッシュレートに自動同期
   → 滑らか（通常60fps）
2. タブが非表示なら一時停止
   → 省エネ
3. ブラウザが最適化
   → 高速
```

**仕組みの違い**:

```
setInterval:
あなた: 「16msごとに実行して」
ブラウザ: 「了解、でも今忙しいから20msかかった」
→ ズレが蓄積

requestAnimationFrame:
あなた: 「次のフレームで実行して」
ブラウザ: 「次のリフレッシュタイミングで実行するね」
→ 常に同期
```

### 0-5. ハードウェアアクセラレーション

**GPUを使ったアニメーション**:

特定のCSSプロパティはGPUで処理されます：

```css
/* ✅ GPUで高速（compositing） */
.fast {
  transform: translateX(100px);
  opacity: 0.5;
}

/* ❌ CPUで遅い（layout） */
.slow {
  left: 100px;
  margin-left: 100px;
}
```

**なぜ transform が速いのか**:

```
left を変更:
1. レイアウト再計算（全要素の位置を再計算）
   ↓
2. ペイント（再描画）
   ↓
3. コンポジット
   ↓
4. 画面に表示
= 遅い（数十ミリ秒）

transform を変更:
1. コンポジット（GPU層を移動するだけ）
   ↓
2. 画面に表示
= 速い（1ミリ秒以下）
```

**視覚的な理解**:

```
ブラウザのレンダリングレイヤー:

Layer 1: 背景
Layer 2: コンテンツ
Layer 3: transform を使った要素（GPU層）

transformを変更 → Layer 3だけ移動（超高速）
leftを変更 → 全レイヤー再計算（遅い）
```

---

## 1. CSSアニメーション

### 1-1. Transition（トランジション）

状態の変化を滑らかにします。

```css
.button {
  background-color: blue;
  transform: scale(1);
  transition: all 0.3s ease;
}

.button:hover {
  background-color: red;
  transform: scale(1.1);
}
```

**transitionの4つのプロパティ**:

```css
.element {
  transition-property: transform;     /* 何を */
  transition-duration: 0.3s;          /* どれくらいの時間で */
  transition-timing-function: ease;   /* どんなカーブで */
  transition-delay: 0s;               /* 何秒後に */

  /* 短縮記法 */
  transition: transform 0.3s ease 0s;
}
```

**timing-function（イージング）の種類**:

```css
/* 徐々に加速、徐々に減速（最も自然） */
transition-timing-function: ease;

/* 一定速度 */
transition-timing-function: linear;

/* 最初ゆっくり、後速く */
transition-timing-function: ease-in;

/* 最初速く、後ゆっくり */
transition-timing-function: ease-out;

/* 最初と最後がゆっくり */
transition-timing-function: ease-in-out;

/* カスタム（ベジェ曲線） */
transition-timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

**視覚的なイージングの違い**:

```
linear:
位置
│    ／
│   ／
│  ／
│ ／
└────── 時間
  等速

ease:
位置
│      ／‾‾
│    ／
│   ／
│  ╱
└────── 時間
  加速→減速

ease-in-out:
位置
│     ／￣＼
│    ／    ＼
│   ／      ＼
│  ╱        ＼
└────── 時間
  ゆっくり→速く→ゆっくり
```

### 1-2. Animation（キーフレームアニメーション）

複雑なアニメーションシーケンスを定義できます。

```css
@keyframes slideIn {
  0% {
    transform: translateX(-100%);
    opacity: 0;
  }
  60% {
    transform: translateX(20px);
  }
  100% {
    transform: translateX(0);
    opacity: 1;
  }
}

.element {
  animation: slideIn 1s ease-out;
}
```

**animationの全プロパティ**:

```css
.element {
  animation-name: slideIn;              /* どのキーフレームを */
  animation-duration: 1s;               /* 何秒で */
  animation-timing-function: ease-out;  /* どんなカーブで */
  animation-delay: 0.5s;                /* 何秒後に開始 */
  animation-iteration-count: infinite;  /* 何回繰り返す */
  animation-direction: alternate;       /* 往復するか */
  animation-fill-mode: forwards;        /* 終了後の状態 */
  animation-play-state: running;        /* 一時停止可能 */

  /* 短縮記法 */
  animation: slideIn 1s ease-out 0.5s infinite alternate forwards;
}
```

**実用例 - ローディングアニメーション**:

```css
@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.loader {
  width: 50px;
  height: 50px;
  border: 5px solid #f3f3f3;
  border-top: 5px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}
```

---

## 2. Framer Motion

React用の強力なアニメーションライブラリです。

### 2-1. インストールとセットアップ

```bash
npm install framer-motion
```

### 2-2. 基本的な使い方

```tsx
'use client'

import { motion } from 'framer-motion';

export default function AnimatedButton() {
  return (
    <motion.button
      whileHover={{ scale: 1.1 }}
      whileTap={{ scale: 0.95 }}
      className="px-6 py-3 bg-blue-500 text-white rounded-lg"
    >
      クリックしてね
    </motion.button>
  );
}
```

**なぜFramer Motionが優れているのか**:

```
CSSだけ:
<button className="hover:scale-110">
  → ホバー時のみ
  → マウントアニメーションは難しい

Framer Motion:
<motion.button
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  whileHover={{ scale: 1.1 }}
  whileTap={{ scale: 0.95 }}
  exit={{ opacity: 0 }}
>
  → あらゆるタイミングで簡単にアニメーション
```

### 2-3. variants（バリアント）

複雑なアニメーションシーケンスを定義できます。

```tsx
'use client'

import { motion } from 'framer-motion';

const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1 // 子要素を0.1秒ずつずらす
    }
  }
};

const itemVariants = {
  hidden: { x: -20, opacity: 0 },
  visible: { x: 0, opacity: 1 }
};

export default function StaggeredList() {
  const items = ['アイテム1', 'アイテム2', 'アイテム3', 'アイテム4'];

  return (
    <motion.ul
      variants={containerVariants}
      initial="hidden"
      animate="visible"
      className="space-y-4"
    >
      {items.map((item, index) => (
        <motion.li
          key={index}
          variants={itemVariants}
          className="p-4 bg-white rounded shadow"
        >
          {item}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```

**staggerChildrenの仕組み**:

```
時間軸:
0.0s: アイテム1が表示開始
0.1s: アイテム2が表示開始
0.2s: アイテム3が表示開始
0.3s: アイテム4が表示開始

視覚効果:
アイテム1 ─→ 表示
  ↓ 0.1s
アイテム2 ─→ 表示
  ↓ 0.1s
アイテム3 ─→ 表示
  ↓ 0.1s
アイテム4 ─→ 表示

→ 滝のように流れる印象
```

### 2-4. スクロールアニメーション

```tsx
'use client'

import { motion, useScroll, useTransform } from 'framer-motion';
import { useRef } from 'react';

export default function ScrollAnimation() {
  const ref = useRef(null);
  const { scrollYProgress } = useScroll({
    target: ref,
    offset: ["start end", "end start"]
  });

  const y = useTransform(scrollYProgress, [0, 1], [100, -100]);
  const opacity = useTransform(scrollYProgress, [0, 0.5, 1], [0, 1, 0]);

  return (
    <div className="h-[200vh]">
      <motion.div
        ref={ref}
        style={{ y, opacity }}
        className="sticky top-0 h-screen flex items-center justify-center"
      >
        <div className="text-6xl font-bold">スクロールで変化</div>
      </motion.div>
    </div>
  );
}
```

**仕組みの解説**:

```
scrollYProgress:
0 → 要素がビューポートの下端に入った時
1 → 要素がビューポートの上端を出た時

useTransform:
scrollYProgress が 0→1 に変化する時
y を 100→-100 に変換
opacity を 0→1→0 に変換

結果:
スクロールするに従って：
- 下から上に移動
- フェードイン→フェードアウト
```

---

## 3. 高度なインタラクション

### 3-1. ドラッグ可能な要素

```tsx
'use client'

import { motion } from 'framer-motion';

export default function DraggableBox() {
  return (
    <div className="h-screen flex items-center justify-center bg-gray-100">
      <motion.div
        drag
        dragConstraints={{
          top: -200,
          left: -200,
          right: 200,
          bottom: 200,
        }}
        dragElastic={0.2}
        className="w-32 h-32 bg-blue-500 rounded-lg cursor-move"
      />
    </div>
  );
}
```

### 3-2. ページ遷移アニメーション

```tsx
// app/layout.tsx
'use client'

import { AnimatePresence, motion } from 'framer-motion';
import { usePathname } from 'next/navigation';

export default function RootLayout({ children }) {
  const pathname = usePathname();

  return (
    <html lang="ja">
      <body>
        <AnimatePresence mode="wait">
          <motion.div
            key={pathname}
            initial={{ opacity: 0, x: 20 }}
            animate={{ opacity: 1, x: 0 }}
            exit={{ opacity: 0, x: -20 }}
            transition={{ duration: 0.3 }}
          >
            {children}
          </motion.div>
        </AnimatePresence>
      </body>
    </html>
  );
}
```

---

## まとめ

この章では以下のことを学びました：

- ✅ アニメーションがUXを向上させる理由
- ✅ CSSアニメーション（transition, animation）
- ✅ requestAnimationFrameの仕組み
- ✅ Framer Motionの基礎と応用
- ✅ スクロールアニメーション
- ✅ ドラッグ&ドロップ
- ✅ ページ遷移アニメーション

これで、魅力的でインタラクティブなWebサイトを作る基礎が身につきました！

## この章で習得すべきスキル

学習を完了したら、以下の項目をチェックしてください：

### 基礎知識の理解
- [ ] 60 FPSとフレームレートの概念を理解している
- [ ] requestAnimationFrame の利点を理解している
- [ ] ハードウェアアクセラレーションを理解している
- [ ] transformとopacityが高速な理由を理解している

### CSS アニメーション
- [ ] CSS transitionを使える
- [ ] transition のプロパティ（duration, timing-function）を理解している
- [ ] @keyframes でアニメーションを定義できる
- [ ] animation プロパティを設定できる

### JavaScript アニメーション
- [ ] requestAnimationFrame を使える
- [ ] setInterval との違いを理解している
- [ ] アニメーションの開始・停止を制御できる
- [ ] イージング関数の概念を理解している

### React アニメーション
- [ ] 状態変化によるアニメーションを実装できる
- [ ] 条件付きレンダリングでアニメーションできる

### Framer Motion
- [ ] Framer Motion をインストールできる
- [ ] motion コンポーネントを使える
- [ ] animate プロップでアニメーションできる
- [ ] variants でアニメーションを定義できる
- [ ] whileHover, whileTap を使える

### スクロールアニメーション
- [ ] スクロール位置を取得できる
- [ ] Intersection Observer API を理解している
- [ ] スクロールに応じたアニメーションを実装できる

### パフォーマンス
- [ ] will-change プロパティの使い方を理解している
- [ ] レイアウトシフトを避ける方法を理解している
- [ ] アニメーションのパフォーマンスを測定できる

### 実践スキル
- [ ] ボタンのホバーアニメーションを実装できる
- [ ] ページ遷移アニメーションを実装できる
- [ ] モーダルの開閉アニメーションを実装できる
- [ ] スクロールで要素をフェードインできる

### 次のステップへの準備
- [ ] UXを向上させるアニメーションの使い方を理解している
- [ ] やりすぎないアニメーションの重要性を理解している

---

## 参考リンク

- [Framer Motion公式ドキュメント](https://www.framer.com/motion/)
- [CSS-Tricks - Animation](https://css-tricks.com/almanac/properties/a/animation/)
- [easings.net](https://easings.net/) - イージング関数の可視化
- [Awwwards](https://www.awwwards.com/) - アニメーションの優れた事例
