# Three.js サンプルコード

## プロジェクトのセットアップ

```bash
# 依存関係のインストール
npm install three
npm install --save-dev @types/three

# 開発サーバーの起動
npm run dev
```

## サンプル一覧

### 1. 基本的な立方体

最もシンプルな3Dシーンです。緑色の立方体が回転します。

**ファイル**: `app/basic-cube/page.tsx`

**学習ポイント**:
- シーン、カメラ、レンダラーの基本
- ジオメトリとマテリアルの作成
- アニメーションループ

### 2. 複数のオブジェクト

立方体、球体、円錐を並べて表示します。

**ファイル**: `app/multiple-objects/page.tsx`

**学習ポイント**:
- 複数のオブジェクトの配置
- position.x/y/zでの位置調整
- 異なる回転速度の設定

### 3. ライティング

光源を追加して、立体感のある表示を実現します。

**ファイル**: `app/lighting-demo/page.tsx`

**学習ポイント**:
- 環境光とポイントライト
- MeshStandardMaterialの使用
- metalness と roughness の調整

### 4. インタラクティブシーン

マウスでカメラを操作できるシーンです。

**ファイル**: `app/interactive-scene/page.tsx`

**学習ポイント**:
- OrbitControlsの使用
- マウス操作の実装
- ダンピング効果

## トラブルシューティング

### エラー: "Cannot find module 'three'"

```bash
npm install three
```

### 画面が真っ黒になる

- カメラの位置を確認してください（`camera.position.z`が0だとオブジェクトの中にいる状態）
- 光源が必要なマテリアルを使っている場合、ライトを追加してください

### アニメーションが動かない

- `requestAnimationFrame(animate)` が呼ばれているか確認
- `renderer.render(scene, camera)` が実行されているか確認

## さらに学ぶために

- [Three.js Journey](https://threejs-journey.com/) - 有料だが最も包括的なコース
- [Three.js公式Examples](https://threejs.org/examples/) - 多数のサンプル
- [Bruno Simon's Portfolio](https://bruno-simon.com/) - Three.jsの可能性を示す作品
