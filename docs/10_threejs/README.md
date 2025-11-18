# 第10章: Three.jsで3Dグラフィックス入門

## 学習目標

この章では、Three.jsを使って3Dグラフィックスをブラウザ上で表現する方法を学びます。

- **なぜ3DグラフィックスがWebで動くのかを理解する**
- **Three.jsの基本概念（シーン、カメラ、レンダラー）を理解する**
- **3D空間の座標系を理解する**
- Three.jsの基本セットアップ
- 3Dオブジェクトの作成と操作
- ライティングとマテリアル
- アニメーション
- インタラクティブな3D体験

**成果物**: インタラクティブな3Dシーン

---

## 0. 3DグラフィックスがWebで動く仕組み

### 0-1. なぜブラウザで3Dが表示できるのか

**WebGLの登場**:

2011年、ブラウザでGPU（グラフィックス処理ユニット）を使える技術「WebGL」が登場しました。

```
従来:
ブラウザ = 2D表示のみ（HTML、CSS、2Dの画像）
3Dゲームやアプリ = 別途ソフトウェアが必要

WebGL登場後:
ブラウザ = GPUを直接操作できる
→ 3Dグラフィックスがブラウザで動く！
```

**GPUとは**:

- **CPU（Central Processing Unit）**: 汎用的な計算が得意
- **GPU（Graphics Processing Unit）**: グラフィックス処理に特化
  - 大量の並列計算が超高速
  - 3D描画に最適

**ブラウザでの3D描画の流れ**:

```
1. JavaScript で3Dシーンを定義
   ↓
2. WebGL が GPU に命令を送る
   ↓
3. GPU が3D計算を実行
   - 頂点の座標計算
   - ライティング計算
   - テクスチャ適用
   ↓
4. 2D画面に投影（レンダリング）
   ↓
5. <canvas> 要素に描画
```

### 0-2. Three.jsとは何か

**WebGLの問題点**:

WebGLを直接使うのは非常に難しい：

```javascript
// 生のWebGLコード（三角形1つ描くだけで数百行）
const gl = canvas.getContext('webgl');
const vertexShader = gl.createShader(gl.VERTEX_SHADER);
gl.shaderSource(vertexShader, vertexShaderSource);
gl.compileShader(vertexShader);
// ... さらに数百行続く
```

**Three.jsの解決策**:

Three.jsは、WebGLを簡単に使えるようにするライブラリです：

```javascript
// Three.jsコード（同じ三角形が数行で）
const scene = new THREE.Scene();
const geometry = new THREE.BufferGeometry();
geometry.setFromPoints(points);
const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 });
const triangle = new THREE.Mesh(geometry, material);
scene.add(triangle);
```

**Three.jsの役割**:

```
あなた
  ↓ 簡単なコードを書く
Three.js
  ↓ 複雑な処理を内部で実行
WebGL
  ↓ GPUに命令
GPU
  ↓ 高速計算
画面に3D表示
```

### 0-3. 3D空間の基礎概念

**3次元座標系**:

```
        Y軸（上）
        ↑
        |
        |
        |----→ X軸（右）
       /
      /
     ↓
   Z軸（手前）

- X軸: 左右（-が左、+が右）
- Y軸: 上下（-が下、+が上）
- Z軸: 奥行き（-が奥、+が手前）
```

**3Dオブジェクトの位置**:

```javascript
// オブジェクトを (2, 3, -5) の位置に配置
object.position.set(2, 3, -5);

// X=2 → 中心から右に2
// Y=3 → 中心から上に3
// Z=-5 → 中心から奥に5
```

**視覚的な理解**:

```
原点(0,0,0)を中心とした3D空間:

     (0,5,0)
        ↑
        |
(-5,0,0)+-+--→ (5,0,0)
       /  |
      ↓   |
  (0,0,5) ↓
       (0,-5,0)
```

### 0-4. Three.jsの3大要素

すべての3Dシーンには、必ず以下の3つが必要です：

**1. シーン（Scene）**

3Dオブジェクトを配置する「舞台」です。

```javascript
const scene = new THREE.Scene();

// 例え: 映画のセット
```

**2. カメラ（Camera）**

シーンをどこから見るかを決める「視点」です。

```javascript
const camera = new THREE.PerspectiveCamera(
  75,           // 視野角（広角か望遠か）
  width/height, // アスペクト比
  0.1,          // 最も近い描画距離
  1000          // 最も遠い描画距離
);

// 例え: 映画のカメラ
```

**カメラの種類**:

```
PerspectiveCamera（透視投影）:
遠くのものは小さく見える（人間の目と同じ）
    /\
   /  \
  /    \
 /______\
カメラ  画面

OrthographicCamera（平行投影）:
遠くでも大きさが変わらない（設計図のような）
 |      |
 |      |
 |______|
カメラ  画面
```

**3. レンダラー（Renderer）**

シーンとカメラから画像を生成する「描画エンジン」です。

```javascript
const renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// 例え: 映画の現像機
```

**3つの関係**:

```
シーン（舞台）
  ↓ カメラで撮影
カメラ（視点）
  ↓ レンダラーで描画
レンダラー（描画）
  ↓
<canvas>に表示
```

### 0-5. レンダリングパイプライン

3Dオブジェクトが画面に表示されるまでの流れ：

```
ステップ1: 3D座標定義
オブジェクトの頂点を3D空間に配置
例: 立方体の8つの角の座標

ステップ2: モデル変換
オブジェクトを移動・回転・拡大縮小
例: 立方体を (2,3,4) に移動

ステップ3: ビュー変換
カメラの位置と向きを考慮
例: カメラから見た相対位置に変換

ステップ4: プロジェクション（投影）
3D座標を2D座標に変換
例: 遠近法で奥のものを小さく

ステップ5: ラスタライゼーション
ピクセルごとの色を計算
- ライティング（光の計算）
- テクスチャ（画像の貼り付け）
- シェーディング（影の計算）

ステップ6: フラグメント処理
最終的なピクセル色を決定

ステップ7: 画面に描画
<canvas>に表示
```

**なぜこんなに複雑なのか**:

リアルタイムに3Dを表示するには、**毎秒60回**このプロセスを実行する必要があります。

```
60 FPS（Frames Per Second）
= 1秒間に60枚の画像を生成
= 1枚あたり約16ミリ秒

この短時間で全計算を完了する必要がある
→ GPUの並列処理が必須
```

---

## 1. Three.jsの基本セットアップ

### 1-0. プロジェクトの準備

Next.jsプロジェクトでThree.jsを使う準備をします。

```bash
# Three.jsをインストール
npm install three

# TypeScript型定義もインストール
npm install --save-dev @types/three
```

### 1-1. 最初の3Dシーン

最もシンプルな3Dシーンを作成します。

#### `app/threejs/page.tsx`

```tsx
'use client'

import { useEffect, useRef } from 'react';
import * as THREE from 'three';

export default function ThreeJSDemo() {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    // 1. シーンを作成
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x222222);

    // 2. カメラを作成
    const camera = new THREE.PerspectiveCamera(
      75,                                    // 視野角
      window.innerWidth / window.innerHeight, // アスペクト比
      0.1,                                   // 近クリップ面
      1000                                   // 遠クリップ面
    );
    camera.position.z = 5; // カメラを手前に移動

    // 3. レンダラーを作成
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    containerRef.current.appendChild(renderer.domElement);

    // 4. 立方体を作成
    const geometry = new THREE.BoxGeometry(1, 1, 1); // 幅、高さ、奥行き
    const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 }); // 緑色
    const cube = new THREE.Mesh(geometry, material);
    scene.add(cube); // シーンに追加

    // 5. アニメーションループ
    const animate = () => {
      requestAnimationFrame(animate);

      // 立方体を回転
      cube.rotation.x += 0.01;
      cube.rotation.y += 0.01;

      // シーンをレンダリング
      renderer.render(scene, camera);
    };
    animate();

    // クリーンアップ
    return () => {
      containerRef.current?.removeChild(renderer.domElement);
    };
  }, []);

  return <div ref={containerRef} className="w-full h-screen" />;
}
```

**このコードの詳細解説**:

```tsx
const scene = new THREE.Scene();
```
- 3Dオブジェクトを配置する空間を作成
- `scene.background`で背景色を設定

```tsx
const camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);
```
- **75**: 視野角（FOV = Field of View）
  - 大きいほど広角、小さいほど望遠
  - 人間の視野は約60-70度
- **aspect**: 画面の縦横比
- **0.1**: この距離より近いものは表示されない
- **1000**: この距離より遠いものは表示されない

```tsx
camera.position.z = 5;
```
- カメラをZ軸方向に5移動（手前に引く）
- デフォルトは原点(0,0,0)で、そこに立方体があるので離れる必要がある

```tsx
const geometry = new THREE.BoxGeometry(1, 1, 1);
```
- 立方体の「形状」を定義
- 頂点の座標情報を持つ

```tsx
const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 });
```
- オブジェクトの「材質」を定義
- `MeshBasicMaterial`は光の影響を受けない最もシンプルなマテリアル

```tsx
const cube = new THREE.Mesh(geometry, material);
```
- 形状（geometry）と材質（material）を組み合わせて「メッシュ」を作成
- メッシュ = 3Dオブジェクトの実体

```tsx
cube.rotation.x += 0.01;
cube.rotation.y += 0.01;
```
- X軸とY軸周りに少しずつ回転
- 単位はラジアン（360度 = 2π ≈ 6.28）
- 0.01ラジアン ≈ 0.57度

```tsx
renderer.render(scene, camera);
```
- シーンをカメラの視点でレンダリング
- この命令で実際に画面に描画される

### 1-2. なぜアニメーションが動くのか

```javascript
const animate = () => {
  requestAnimationFrame(animate); // 次のフレームでまた呼ぶ
  cube.rotation.x += 0.01;
  renderer.render(scene, camera);
};
animate(); // 最初の呼び出し
```

**requestAnimationFrame の仕組み**:

```
1回目:
  - cube.rotation.x = 0
  - 描画
  - 次のフレームで animate() を予約

2回目（約16ms後）:
  - cube.rotation.x = 0.01
  - 描画
  - 次のフレームで animate() を予約

3回目（約16ms後）:
  - cube.rotation.x = 0.02
  - 描画
  - 次のフレームで animate() を予約

...無限に繰り返す
```

**なぜ setInterval ではなく requestAnimationFrame なのか**:

```
setInterval:
- ブラウザのリフレッシュレートと同期しない
- タブが非アクティブでも実行される（無駄）
- パフォーマンスが悪い

requestAnimationFrame:
- ブラウザのリフレッシュレートに同期（通常60fps）
- タブが非アクティブなら一時停止（省エネ）
- アニメーション専用に最適化
```

---

## 2. 様々な3Dオブジェクト

### 2-1. 基本的なジオメトリ

Three.jsには多くの組み込みジオメトリがあります。

```tsx
// 球体
const sphereGeometry = new THREE.SphereGeometry(
  1,    // 半径
  32,   // 幅方向の分割数（滑らかさ）
  32    // 高さ方向の分割数
);

// 円柱
const cylinderGeometry = new THREE.CylinderGeometry(
  1,    // 上部の半径
  1,    // 下部の半径
  2,    // 高さ
  32    // 分割数
);

// 円錐（上部の半径を0にする）
const coneGeometry = new THREE.CylinderGeometry(0, 1, 2, 32);

// トーラス（ドーナツ型）
const torusGeometry = new THREE.TorusGeometry(
  1,    // リングの半径
  0.4,  // チューブの太さ
  16,   // チューブの分割数
  100   // リングの分割数
);

// 平面
const planeGeometry = new THREE.PlaneGeometry(5, 5);
```

**分割数とは**:

```
分割数が少ない球体:    分割数が多い球体:
    /\                    ___
   /  \                 /     \
  /____\              |         |
  |\  /|               \     /
  | \/ |                 ‾‾‾
   \/

カクカク              滑らか
（軽い）              （重い）
```

### 2-2. 複数のオブジェクトを配置

```tsx
'use client'

import { useEffect, useRef } from 'react';
import * as THREE from 'three';

export default function MultipleObjects() {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x111111);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.z = 10;

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    containerRef.current.appendChild(renderer.domElement);

    // 立方体（左）
    const cube = new THREE.Mesh(
      new THREE.BoxGeometry(1, 1, 1),
      new THREE.MeshBasicMaterial({ color: 0xff0000 })
    );
    cube.position.x = -3; // 左に移動
    scene.add(cube);

    // 球体（中央）
    const sphere = new THREE.Mesh(
      new THREE.SphereGeometry(0.7, 32, 32),
      new THREE.MeshBasicMaterial({ color: 0x00ff00 })
    );
    sphere.position.x = 0; // 中央
    scene.add(sphere);

    // 円錐（右）
    const cone = new THREE.Mesh(
      new THREE.ConeGeometry(0.7, 1.5, 32),
      new THREE.MeshBasicMaterial({ color: 0x0000ff })
    );
    cone.position.x = 3; // 右に移動
    scene.add(cone);

    // アニメーション
    const animate = () => {
      requestAnimationFrame(animate);

      cube.rotation.x += 0.01;
      cube.rotation.y += 0.01;

      sphere.rotation.x += 0.005;
      sphere.rotation.y += 0.005;

      cone.rotation.x += 0.015;
      cone.rotation.y += 0.015;

      renderer.render(scene, camera);
    };
    animate();

    return () => {
      containerRef.current?.removeChild(renderer.domElement);
    };
  }, []);

  return <div ref={containerRef} className="w-full h-screen" />;
}
```

---

## 3. ライティング（光源）

### 3-1. なぜ光が必要なのか

`MeshBasicMaterial`は光の影響を受けませんが、リアルな3Dには光が必須です。

```
光なし（MeshBasicMaterial）:
  - 平面的に見える
  - 立体感がない
  - ベタ塗り

光あり（MeshStandardMaterial + Light）:
  - 立体的に見える
  - 陰影がつく
  - リアル
```

### 3-2. 光源の種類

```tsx
// 環境光（全体を均等に照らす）
const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
scene.add(ambientLight);

// ポイントライト（電球のように一点から放射）
const pointLight = new THREE.PointLight(0xffffff, 1);
pointLight.position.set(5, 5, 5);
scene.add(pointLight);

// ディレクショナルライト（太陽のように一方向から）
const directionalLight = new THREE.DirectionalLight(0xffffff, 1);
directionalLight.position.set(0, 10, 0);
scene.add(directionalLight);

// スポットライト（懐中電灯のように）
const spotLight = new THREE.SpotLight(0xffffff, 1);
spotLight.position.set(0, 10, 0);
spotLight.angle = Math.PI / 6; // 照射角度
scene.add(spotLight);
```

### 3-3. 光を受けるマテリアル

```tsx
// 光の影響を受けるマテリアル
const material = new THREE.MeshStandardMaterial({
  color: 0x00ff00,
  metalness: 0.5,  // 金属感（0-1）
  roughness: 0.5   // 粗さ（0-1）
});

// metalness: 1, roughness: 0 → 鏡のような金属
// metalness: 0, roughness: 1 → ざらざらしたマット
```

**完全な例**:

```tsx
'use client'

import { useEffect, useRef } from 'react';
import * as THREE from 'three';

export default function LightingDemo() {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x222222);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.z = 5;

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    containerRef.current.appendChild(renderer.domElement);

    // 環境光を追加（全体をほんのり照らす）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.3);
    scene.add(ambientLight);

    // ポイントライトを追加（強い光源）
    const pointLight = new THREE.PointLight(0xffffff, 1);
    pointLight.position.set(3, 3, 3);
    scene.add(pointLight);

    // 球体（光を受けるマテリアル）
    const sphere = new THREE.Mesh(
      new THREE.SphereGeometry(1, 64, 64),
      new THREE.MeshStandardMaterial({
        color: 0x00aaff,
        metalness: 0.7,
        roughness: 0.3
      })
    );
    scene.add(sphere);

    // アニメーション
    const animate = () => {
      requestAnimationFrame(animate);
      sphere.rotation.y += 0.005;
      renderer.render(scene, camera);
    };
    animate();

    return () => {
      containerRef.current?.removeChild(renderer.domElement);
    };
  }, []);

  return <div ref={containerRef} className="w-full h-screen" />;
}
```

---

## 4. インタラクション（マウス操作）

### 4-1. OrbitControls

Three.jsの`OrbitControls`を使うと、マウスでカメラを操作できます。

```bash
# OrbitControlsをインポートするための設定
npm install three
```

```tsx
'use client'

import { useEffect, useRef } from 'react';
import * as THREE from 'three';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls';

export default function InteractiveScene() {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x222222);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.z = 5;

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    containerRef.current.appendChild(renderer.domElement);

    // OrbitControlsを追加
    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true; // 滑らかな動き
    controls.dampingFactor = 0.05;

    // 照明
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
    scene.add(ambientLight);

    const pointLight = new THREE.PointLight(0xffffff, 1);
    pointLight.position.set(5, 5, 5);
    scene.add(pointLight);

    // トーラス（ドーナツ型）
    const torus = new THREE.Mesh(
      new THREE.TorusGeometry(1, 0.4, 16, 100),
      new THREE.MeshStandardMaterial({ color: 0xff6347 })
    );
    scene.add(torus);

    // アニメーション
    const animate = () => {
      requestAnimationFrame(animate);

      controls.update(); // OrbitControlsを更新

      torus.rotation.x += 0.01;
      torus.rotation.y += 0.005;

      renderer.render(scene, camera);
    };
    animate();

    return () => {
      containerRef.current?.removeChild(renderer.domElement);
    };
  }, []);

  return (
    <div>
      <div ref={containerRef} className="w-full h-screen" />
      <div className="absolute top-4 left-4 bg-black bg-opacity-50 text-white p-4 rounded">
        <p>マウスでドラッグ: 回転</p>
        <p>マウスホイール: ズーム</p>
        <p>右クリックドラッグ: 移動</p>
      </div>
    </div>
  );
}
```

---

## まとめ

この章では以下のことを学びました：

- ✅ WebGLと3Dグラフィックスの仕組み
- ✅ Three.jsの基本概念（シーン、カメラ、レンダラー）
- ✅ 3D空間の座標系
- ✅ 様々なジオメトリの作成
- ✅ ライティングとマテリアル
- ✅ アニメーション
- ✅ マウスによるインタラクション

次の章では、より高度なアニメーションとインタラクションについて学びます。

## この章で習得すべきスキル

学習を完了したら、以下の項目をチェックしてください：

### 基礎知識の理解
- [ ] WebGLとは何かを理解している
- [ ] GPUアクセラレーションの利点を理解している
- [ ] 3D座標系（X, Y, Z軸）を理解している
- [ ] Three.jsの3要素（Scene, Camera, Renderer）を理解している

### Three.js 基本
- [ ] Three.jsをプロジェクトにインストールできる
- [ ] Scene（シーン）を作成できる
- [ ] Camera（カメラ）を設定できる
- [ ] Renderer（レンダラー）を設定できる

### 3Dオブジェクト
- [ ] 基本的なジオメトリ（Box, Sphere, Plane）を作成できる
- [ ] マテリアルを設定できる
- [ ] Mesh（メッシュ）を作成できる
- [ ] シーンにオブジェクトを追加できる

### アニメーション
- [ ] requestAnimationFrame を理解している
- [ ] オブジェクトを回転させられる
- [ ] オブジェクトを移動させられる
- [ ] アニメーションループを実装できる

### ライティング
- [ ] ライトの種類を理解している
- [ ] AmbientLight（環境光）を追加できる
- [ ] DirectionalLight（平行光源）を追加できる

### インタラクション
- [ ] マウスイベントを処理できる
- [ ] カメラを制御できる
- [ ] OrbitControls を使える

### 実践スキル
- [ ] 回転する立方体を作成できる
- [ ] 簡単な3Dシーンを作成できる
- [ ] Reactと Three.js を統合できる

### 次のステップへの準備
- [ ] より高度な3D表現の可能性を理解している
- [ ] React Three Fiber の存在を知っている

---

## 参考リンク

- [Three.js公式ドキュメント](https://threejs.org/docs/)
- [Three.js Examples](https://threejs.org/examples/)
- [WebGL Fundamentals](https://webglfundamentals.org/)
