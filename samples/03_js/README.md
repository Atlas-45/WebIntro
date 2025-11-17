# 第3章: JavaScript基礎 - サンプルコード

インタラクティブUIのサンプルコードです。

## セットアップ

```bash
npx create-next-app@latest interactive-ui
cd interactive-ui
npm run dev
```

## サンプル1: カウンターアプリ

### `src/app/page.tsx`

```tsx
'use client'

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100">
      <div className="bg-white rounded-lg shadow-lg p-8 text-center">
        <h1 className="text-3xl font-bold mb-8">カウンター</h1>

        <div className="text-6xl font-bold mb-8 text-blue-600">
          {count}
        </div>

        <div className="flex gap-4 justify-center">
          <button
            onClick={() => setCount(count - 1)}
            className="px-6 py-3 bg-red-500 text-white rounded-lg hover:bg-red-600 transition"
          >
            -1
          </button>

          <button
            onClick={() => setCount(0)}
            className="px-6 py-3 bg-gray-500 text-white rounded-lg hover:bg-gray-600 transition"
          >
            リセット
          </button>

          <button
            onClick={() => setCount(count + 1)}
            className="px-6 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition"
          >
            +1
          </button>
        </div>
      </div>
    </div>
  )
}
```

## サンプル2: トグル表示

新しいページ `src/app/toggle/page.tsx` を作成:

```tsx
'use client'

import { useState } from 'react'

export default function Toggle() {
  const [isVisible, setIsVisible] = useState(true)

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100">
      <div className="bg-white rounded-lg shadow-lg p-8">
        <h1 className="text-2xl font-bold mb-4">トグル表示</h1>

        <button
          onClick={() => setIsVisible(!isVisible)}
          className="px-6 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 mb-4"
        >
          {isVisible ? "非表示" : "表示"}
        </button>

        {isVisible && (
          <div className="p-4 bg-blue-50 rounded-lg">
            <p className="text-gray-700">
              これは表示/非表示を切り替えられるコンテンツです。
            </p>
          </div>
        )}
      </div>
    </div>
  )
}
```

## サンプル3: カラーチェンジャー（課題解答）

`src/app/color/page.tsx`:

```tsx
'use client'

import { useState } from 'react'

export default function ColorChanger() {
  const [bgColor, setBgColor] = useState('bg-white')

  const colors = [
    { name: '赤', class: 'bg-red-100', buttonClass: 'bg-red-200' },
    { name: '青', class: 'bg-blue-100', buttonClass: 'bg-blue-200' },
    { name: '緑', class: 'bg-green-100', buttonClass: 'bg-green-200' },
    { name: '黄', class: 'bg-yellow-100', buttonClass: 'bg-yellow-200' },
  ]

  return (
    <div className={`min-h-screen flex items-center justify-center ${bgColor} transition-colors duration-300`}>
      <div className="bg-white rounded-lg shadow-lg p-8">
        <h1 className="text-2xl font-bold mb-6">カラーチェンジャー</h1>
        <div className="flex gap-3">
          {colors.map((color) => (
            <button
              key={color.class}
              onClick={() => setBgColor(color.class)}
              className={`px-4 py-2 ${color.buttonClass} rounded-lg border-2 hover:scale-105 transition`}
            >
              {color.name}
            </button>
          ))}
        </div>
      </div>
    </div>
  )
}
```

## サンプル4: 文字数カウンター（課題解答）

`src/app/text-counter/page.tsx`:

```tsx
'use client'

import { useState } from 'react'

export default function TextCounter() {
  const [text, setText] = useState('')

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100">
      <div className="bg-white rounded-lg shadow-lg p-8 w-full max-w-md">
        <h1 className="text-2xl font-bold mb-4">文字数カウンター</h1>

        <textarea
          value={text}
          onChange={(e) => setText(e.target.value)}
          className="w-full h-32 p-3 border rounded-lg mb-4 focus:outline-none focus:ring-2 focus:ring-blue-500"
          placeholder="テキストを入力してください"
        />

        <div className="flex justify-between items-center">
          <button
            onClick={() => setText('')}
            className="px-4 py-2 bg-gray-500 text-white rounded-lg hover:bg-gray-600"
          >
            クリア
          </button>

          <div className="text-right text-lg">
            <span className="font-bold text-blue-600">{text.length}</span>
            <span className="text-gray-600"> 文字</span>
          </div>
        </div>
      </div>
    </div>
  )
}
```

## 動作確認

```bash
npm run dev
```

- カウンター: `http://localhost:3000`
- トグル: `http://localhost:3000/toggle`
- カラーチェンジャー: `http://localhost:3000/color`
- 文字数カウンター: `http://localhost:3000/text-counter`

## 学習のヒント

1. `useState` を使って状態を管理
2. イベントハンドラ（`onClick`, `onChange`）で状態を更新
3. 状態が変わると自動的に再レンダリング
4. クライアントコンポーネントには `'use client'` が必要
