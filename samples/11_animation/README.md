# アニメーション サンプルコード

## プロジェクトのセットアップ

```bash
# 依存関係のインストール
npm install framer-motion

# 開発サーバーの起動
npm run dev
```

## サンプル一覧

### 1. CSSトランジション

基本的なホバーエフェクトとトランジションです。

**ファイル**: `app/css-transitions/page.tsx`

**学習ポイント**:
- transition プロパティの使い方
- イージング関数の種類
- transform プロパティの活用

### 2. CSSキーフレームアニメーション

複雑なアニメーションシーケンスです。

**ファイル**: `app/css-keyframes/page.tsx`

**学習ポイント**:
- @keyframes の定義
- animation プロパティの設定
- 無限ループアニメーション

### 3. Framer Motion基礎

Framer Motionの基本的な使い方です。

**ファイル**: `app/framer-basics/page.tsx`

**学習ポイント**:
- motion コンポーネント
- whileHover と whileTap
- initial と animate

### 4. Staggerアニメーション

リスト項目が順番に表示されるアニメーションです。

**ファイル**: `app/stagger-animation/page.tsx`

**学習ポイント**:
- variants の使い方
- staggerChildren
- 親子関係のアニメーション

### 5. スクロールアニメーション

スクロールに応じて要素が変化します。

**ファイル**: `app/scroll-animation/page.tsx`

**学習ポイント**:
- useScroll フック
- useTransform フック
- スクロール進捗の活用

### 6. ドラッグ&ドロップ

ドラッグ可能な要素です。

**ファイル**: `app/draggable/page.tsx`

**学習ポイント**:
- drag プロパティ
- dragConstraints
- dragElastic

## パフォーマンスのベストプラクティス

### 1. GPUアクセラレーションを活用

```css
/* ✅ 良い - GPUで処理 */
.element {
  transform: translateX(100px);
  opacity: 0.5;
}

/* ❌ 悪い - CPUで処理 */
.element {
  left: 100px;
  margin-left: 100px;
}
```

### 2. will-change を使う（注意して）

```css
.element {
  /* アニメーション前に追加 */
  will-change: transform;
}

/* アニメーション後は削除すること！ */
```

### 3. requestAnimationFrame を使う

```javascript
// ✅ 良い
function animate() {
  // アニメーション処理
  requestAnimationFrame(animate);
}

// ❌ 悪い
setInterval(() => {
  // アニメーション処理
}, 16);
```

## トラブルシューティング

### アニメーションがカクつく

1. Chrome DevToolsのPerformanceタブで計測
2. 60fps未満なら最適化が必要
3. transform と opacity 以外のプロパティを変更していないか確認

### Framer Motionのエラー

```
Error: Hydration failed
```

→ `'use client'` ディレクティブを追加してください

### メモリリーク

- useEffectのクリーンアップ関数を忘れずに
- イベントリスナーを適切に削除

## さらに学ぶために

- [Framer Motion Examples](https://www.framer.com/motion/examples/)
- [CSS Animation Rocks](https://cssanimation.rocks/)
- [Motion Design for Developers](https://motion.dev/)
