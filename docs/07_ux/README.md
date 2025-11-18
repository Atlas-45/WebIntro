# 第7章: UX向上

## 学習目標

ユーザー体験を向上させるテクニックを学びます。

- フォームのバリデーション
- ローディング状態の表示
- エラーハンドリング
- API通信
- SPA（Single Page Application）の強化

**成果物**: 簡易Webサービス

---

## 0. なぜUX（ユーザー体験）が重要なのか？

### 0-1. UXとは何か？技術的な視点から

**UX（User Experience）** とは、ユーザーがWebサイトやアプリを使う際に感じる「すべての体験」のことです。技術的には、以下の要素で構成されます：

```
良いUXの構成要素
┌────────────────────────────────────┐
│ 1. 応答速度                         │
│    → ボタンを押したらすぐ反応する    │
│                                    │
│ 2. フィードバック                   │
│    → 今何が起きているか分かる        │
│                                    │
│ 3. エラー予防                       │
│    → 間違いを事前に防ぐ             │
│                                    │
│ 4. エラー回復                       │
│    → 問題が起きても対処できる        │
│                                    │
│ 5. 一貫性                          │
│    → どこでも同じように動く          │
└────────────────────────────────────┘
```

**なぜ技術者がUXを理解すべきか？**

UXはデザインだけの問題ではありません。技術的な実装が直接UXに影響します：

```javascript
// ❌ 悪いUX - ユーザーに何も伝えない
function handleSubmit() {
  fetch('/api/submit').then(/* ... */);
  // ユーザーは何が起きているか分からない
}

// ✅ 良いUX - 状態を明確に伝える
function handleSubmit() {
  setLoading(true);  // 「処理中です」を表示
  setError(null);    // 前のエラーをクリア

  fetch('/api/submit')
    .then(() => {
      setSuccess(true);  // 「成功しました」を表示
    })
    .catch((err) => {
      setError(err.message);  // 「エラーが発生しました」を表示
    })
    .finally(() => {
      setLoading(false);  // ローディング状態を解除
    });
}
```

### 0-2. フォームはなぜ難しいのか？

フォームは、Webアプリで最も複雑な部分の一つです。その理由を理解しましょう。

**問題1: 状態管理の複雑さ**

フォームには多くの状態が存在します：

```
フォームの状態
┌─────────────────────────────────────┐
│ 入力値の状態                         │
│ ├─ name: "山田太郎"                  │
│ ├─ email: "taro@example.com"        │
│ └─ message: "こんにちは"             │
│                                     │
│ バリデーション状態                   │
│ ├─ nameError: null                  │
│ ├─ emailError: "形式が正しくない"     │
│ └─ messageError: null               │
│                                     │
│ UI状態                              │
│ ├─ loading: false                   │
│ ├─ submitted: false                 │
│ └─ touched: { name: true, ... }     │
└─────────────────────────────────────┘
```

これらすべてを適切に管理しないと、以下の問題が起きます：

```tsx
// ❌ 問題のあるコード
const [name, setName] = useState('');
const [email, setEmail] = useState('');
const [message, setMessage] = useState('');
// 各フィールドごとに state を作ると管理が大変

// ✅ 改善されたコード
const [formData, setFormData] = useState({
  name: '',
  email: '',
  message: ''
});
// オブジェクトでまとめて管理
```

**問題2: 制御されたコンポーネント vs 非制御コンポーネント**

Reactでは、フォームを2つの方法で扱えます：

```tsx
// 制御されたコンポーネント (Controlled Component)
// → Reactの state で値を管理
<input
  value={formData.name}  // Reactが値を持っている
  onChange={(e) => setFormData({ ...formData, name: e.target.value })}
/>

// 非制御コンポーネント (Uncontrolled Component)
// → DOMが値を持っている
<input
  ref={nameRef}  // 必要な時だけ値を取得
  defaultValue="初期値"
/>
```

**なぜ制御されたコンポーネントを使うのか？**

```
制御されたコンポーネントの利点
┌──────────────────────────────────────┐
│ 1. リアルタイムバリデーション         │
│    入力中にエラーを表示できる          │
│                                      │
│ 2. 条件付き入力制御                   │
│    特定の文字だけ許可など             │
│                                      │
│ 3. 動的なフォーム                     │
│    入力値によって次の項目が変わる      │
│                                      │
│ 4. Reactとの統合                     │
│    useState, useEffectと連携しやすい  │
└──────────────────────────────────────┘
```

### 0-3. バリデーションはなぜ必要？

**クライアント側バリデーションの目的**

バリデーションは2箇所で行う必要があります：

```
バリデーションの2層構造
┌─────────────────────────────────────┐
│ フロントエンド (ブラウザ)            │
│ └─ ユーザー体験の向上                │
│    ├─ すぐにエラーを表示             │
│    ├─ 通信前に問題を発見             │
│    └─ サーバー負荷を削減             │
└─────────────────────────────────────┘
         ↓ 送信
┌─────────────────────────────────────┐
│ バックエンド (サーバー)              │
│ └─ セキュリティ確保                  │
│    ├─ 不正なデータを拒否             │
│    ├─ 改ざんを検知                   │
│    └─ データベース保護               │
└─────────────────────────────────────┘
```

**重要**: フロントエンドのバリデーションだけでは**セキュリティ対策にならない**！

理由：

```
攻撃者の視点
┌──────────────────────────────────────┐
│ 1. ブラウザの開発者ツールで          │
│    JavaScriptを無効化できる           │
│                                      │
│ 2. curlやPostmanで直接APIを叩ける    │
│                                      │
│ 3. バリデーションコードを改ざんできる │
└──────────────────────────────────────┘
```

だから：
- **フロントエンド**: UX向上のため（ユーザーフレンドリー）
- **バックエンド**: セキュリティのため（必須）

### 0-4. 非同期処理とは？なぜ必要？

Web開発では、**非同期処理**が避けて通れません。

**同期処理 vs 非同期処理**

```javascript
// 同期処理 (Synchronous)
console.log('1');
console.log('2');
console.log('3');
// 結果: 1, 2, 3 (順番通り)

// 非同期処理 (Asynchronous)
console.log('1');
setTimeout(() => console.log('2'), 1000);
console.log('3');
// 結果: 1, 3, 2 (2が最後)
```

**なぜAPIリクエストは非同期なのか？**

APIリクエストが同期的だったらどうなるか考えてみましょう：

```
同期的なAPIリクエスト（もしあったら）
┌──────────────────────────────────────┐
│ ユーザー: ボタンをクリック            │
│    ↓                                 │
│ ブラウザ: サーバーにリクエスト        │
│    ↓                                 │
│ 【画面がフリーズ】                    │
│ ・スクロールできない                 │
│ ・他のボタンも押せない                │
│ ・何も操作できない                    │
│    ↓                                 │
│ (3秒待機...)                         │
│    ↓                                 │
│ サーバー: レスポンス返す              │
│    ↓                                 │
│ ブラウザ: やっと操作可能に            │
└──────────────────────────────────────┘
```

これでは使い物になりません！

**非同期処理の仕組み**

```
非同期的なAPIリクエスト
┌──────────────────────────────────────┐
│ ユーザー: ボタンをクリック            │
│    ↓                                 │
│ ブラウザ: リクエスト開始              │
│    ↓                                 │
│ 【画面は操作可能】                    │
│ ・スクロールできる                   │
│ ・他の操作もできる                    │
│ ・ローディング表示も出せる            │
│    ↓                                 │
│ (裏でサーバーと通信中...)            │
│    ↓                                 │
│ サーバー: レスポンス到着              │
│    ↓                                 │
│ コールバック/Promise: 結果を処理      │
└──────────────────────────────────────┘
```

**Promise と async/await**

非同期処理を扱う2つの方法：

```javascript
// 1. Promise チェーン（古い書き方）
fetch('/api/data')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));

// 2. async/await（モダンな書き方）
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
```

**なぜ async/await が好まれるのか？**

```javascript
// ❌ Promiseチェーン - 読みにくい
fetch('/api/user')
  .then(res => res.json())
  .then(user => {
    return fetch(`/api/posts/${user.id}`);
  })
  .then(res => res.json())
  .then(posts => {
    return fetch(`/api/comments/${posts[0].id}`);
  })
  .then(res => res.json())
  .then(comments => console.log(comments))
  .catch(err => console.error(err));

// ✅ async/await - 同期的なコードのように読める
async function getData() {
  try {
    const userRes = await fetch('/api/user');
    const user = await userRes.json();

    const postsRes = await fetch(`/api/posts/${user.id}`);
    const posts = await postsRes.json();

    const commentsRes = await fetch(`/api/comments/${posts[0].id}`);
    const comments = await commentsRes.json();

    console.log(comments);
  } catch (err) {
    console.error(err);
  }
}
```

### 0-5. なぜローディング状態を表示するのか？

**人間の知覚と時間**

人間が「遅い」と感じる時間には科学的な基準があります：

```
ユーザーが感じる時間
┌──────────────────────────────────────┐
│ 0.1秒以内                            │
│ → 瞬時と感じる（何も表示不要）        │
│                                      │
│ 0.1〜1.0秒                           │
│ → 遅延を感じ始める                   │
│   （ローディング表示を推奨）          │
│                                      │
│ 1.0秒以上                            │
│ → 明らかに遅い                       │
│   （ローディング表示が必須）          │
│                                      │
│ 10秒以上                             │
│ → プログレスバーが必要                │
│   （「あと何%」を表示）               │
└──────────────────────────────────────┘
```

**ローディング状態の実装パターン**

```tsx
function DataFetcher() {
  const [loading, setLoading] = useState(false);
  const [data, setData] = useState(null);

  const fetchData = async () => {
    setLoading(true);  // ← ローディング開始

    try {
      const res = await fetch('/api/data');
      const json = await res.json();
      setData(json);
    } finally {
      setLoading(false);  // ← 成功でも失敗でも終了
    }
  };

  // UIの状態による表示切り替え
  if (loading) return <LoadingSpinner />;
  if (!data) return <button onClick={fetchData}>読み込む</button>;
  return <DataDisplay data={data} />;
}
```

**なぜ `finally` を使うのか？**

```javascript
// ❌ 問題のあるコード
try {
  const data = await fetch('/api/data');
  setLoading(false);  // 成功時だけ false になる
} catch (error) {
  setError(error);
  setLoading(false);  // 同じコードを2回書く必要がある
}

// ✅ 改善されたコード
try {
  const data = await fetch('/api/data');
} catch (error) {
  setError(error);
} finally {
  setLoading(false);  // 成功・失敗に関わらず実行される
}
```

### 0-6. エラーハンドリングの重要性

**エラーハンドリングがないとどうなるか？**

```
エラーハンドリングなしの動作
┌──────────────────────────────────────┐
│ ユーザー: ボタンをクリック            │
│    ↓                                 │
│ アプリ: APIリクエスト送信             │
│    ↓                                 │
│ サーバー: エラー (404 Not Found)      │
│    ↓                                 │
│ ユーザー: ...何も起きない？           │
│           壊れた？                    │
│           もう一度押してみよう...     │
│           (無限にボタンを押す)        │
└──────────────────────────────────────┘
```

**適切なエラーハンドリング**

```
エラーハンドリングありの動作
┌──────────────────────────────────────┐
│ ユーザー: ボタンをクリック            │
│    ↓                                 │
│ アプリ: APIリクエスト送信             │
│    ↓                                 │
│ サーバー: エラー (404 Not Found)      │
│    ↓                                 │
│ アプリ: エラーメッセージ表示          │
│        「データが見つかりませんでした」│
│    ↓                                 │
│ ユーザー: 問題を理解できる            │
│           対処方法が分かる            │
└──────────────────────────────────────┘
```

**エラーの種類と対処法**

```typescript
// ネットワークエラーの分類
async function fetchData() {
  try {
    const res = await fetch('/api/data');

    // HTTPステータスコードで判断
    if (res.status === 404) {
      throw new Error('データが見つかりません');
    }
    if (res.status === 401) {
      throw new Error('ログインが必要です');
    }
    if (res.status === 500) {
      throw new Error('サーバーエラーが発生しました');
    }
    if (!res.ok) {
      throw new Error('通信エラーが発生しました');
    }

    return await res.json();
  } catch (error) {
    // ネットワークエラー（インターネット接続なし等）
    if (error instanceof TypeError) {
      throw new Error('インターネット接続を確認してください');
    }
    throw error;
  }
}
```

**エラーメッセージのベストプラクティス**

```
悪いエラーメッセージ
❌ "エラーが発生しました"
   → 何のエラー？どうすればいい？

良いエラーメッセージ
✅ "インターネット接続を確認してください"
   → 原因と対処法が明確

✅ "メールアドレスの形式が正しくありません"
   → 何が間違っているか分かる

✅ "パスワードは8文字以上で入力してください"
   → どう修正すればいいか分かる
```

---

## 1. フォーム処理

### 1-1. 基本的なフォーム

```tsx
'use client'

import { useState } from 'react';

export default function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log('送信データ:', formData);
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement>) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label className="block mb-2">名前</label>
        <input
          type="text"
          name="name"
          value={formData.name}
          onChange={handleChange}
          className="w-full px-4 py-2 border rounded"
          required
        />
      </div>

      <div>
        <label className="block mb-2">メール</label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          className="w-full px-4 py-2 border rounded"
          required
        />
      </div>

      <div>
        <label className="block mb-2">メッセージ</label>
        <textarea
          name="message"
          value={formData.message}
          onChange={handleChange}
          className="w-full px-4 py-2 border rounded"
          rows={5}
          required
        />
      </div>

      <button
        type="submit"
        className="px-6 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
      >
        送信
      </button>
    </form>
  );
}
```

### 1-2. バリデーション

```tsx
'use client'

import { useState } from 'react';

interface Errors {
  name?: string;
  email?: string;
  message?: string;
}

export default function ValidatedForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });
  const [errors, setErrors] = useState<Errors>({});

  const validate = (): boolean => {
    const newErrors: Errors = {};

    if (!formData.name.trim()) {
      newErrors.name = '名前を入力してください';
    }

    if (!formData.email.trim()) {
      newErrors.email = 'メールアドレスを入力してください';
    } else if (!/\S+@\S+\.\S+/.test(formData.email)) {
      newErrors.email = '有効なメールアドレスを入力してください';
    }

    if (!formData.message.trim()) {
      newErrors.message = 'メッセージを入力してください';
    } else if (formData.message.length < 10) {
      newErrors.message = 'メッセージは10文字以上で入力してください';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (validate()) {
      console.log('送信成功:', formData);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label className="block mb-2">名前</label>
        <input
          type="text"
          name="name"
          value={formData.name}
          onChange={(e) => setFormData({ ...formData, name: e.target.value })}
          className={`w-full px-4 py-2 border rounded ${
            errors.name ? 'border-red-500' : ''
          }`}
        />
        {errors.name && (
          <p className="text-red-500 text-sm mt-1">{errors.name}</p>
        )}
      </div>

      {/* 他のフィールドも同様 */}
    </form>
  );
}
```

---

## 2. ローディング状態

### 2-1. ローディングインジケーター

```tsx
'use client'

import { useState } from 'react';

export default function DataFetcher() {
  const [loading, setLoading] = useState(false);
  const [data, setData] = useState(null);

  const fetchData = async () => {
    setLoading(true);
    try {
      const res = await fetch('https://api.example.com/data');
      const json = await res.json();
      setData(json);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <button onClick={fetchData} disabled={loading}>
        {loading ? '読み込み中...' : 'データを取得'}
      </button>

      {loading && (
        <div className="flex justify-center items-center mt-4">
          <div className="animate-spin h-8 w-8 border-4 border-blue-500 border-t-transparent rounded-full" />
        </div>
      )}

      {data && <pre>{JSON.stringify(data, null, 2)}</pre>}
    </div>
  );
}
```

---

## 3. エラーハンドリング

```tsx
'use client'

import { useState } from 'react';

interface ErrorState {
  message: string;
  type: 'error' | 'warning' | 'info';
}

export default function ErrorHandling() {
  const [error, setError] = useState<ErrorState | null>(null);

  const handleAction = async () => {
    try {
      const res = await fetch('https://api.example.com/data');
      if (!res.ok) {
        throw new Error('データの取得に失敗しました');
      }
      const data = await res.json();
      console.log(data);
    } catch (err) {
      setError({
        message: err instanceof Error ? err.message : 'エラーが発生しました',
        type: 'error'
      });
    }
  };

  return (
    <div>
      {error && (
        <div className={`p-4 rounded mb-4 ${
          error.type === 'error' ? 'bg-red-100 text-red-700' :
          error.type === 'warning' ? 'bg-yellow-100 text-yellow-700' :
          'bg-blue-100 text-blue-700'
        }`}>
          <div className="flex justify-between items-center">
            <span>{error.message}</span>
            <button onClick={() => setError(null)} className="font-bold">
              ×
            </button>
          </div>
        </div>
      )}

      <button onClick={handleAction}>
        アクションを実行
      </button>
    </div>
  );
}
```

---

## 4. API通信

### 4-1. カスタムフック for API

```tsx
// hooks/useApi.ts
import { useState, useEffect } from 'react';

export function useApi<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        const res = await fetch(url);
        if (!res.ok) throw new Error('Failed to fetch');
        const json = await res.json();
        setData(json);
      } catch (err) {
        setError(err instanceof Error ? err.message : 'エラーが発生しました');
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

// 使用例
export default function Posts() {
  const { data, loading, error } = useApi<Post[]>('https://jsonplaceholder.typicode.com/posts');

  if (loading) return <div>読み込み中...</div>;
  if (error) return <div>エラー: {error}</div>;

  return (
    <div>
      {data?.map(post => (
        <div key={post.id}>{post.title}</div>
      ))}
    </div>
  );
}
```

---

## 5. 簡易Webサービスの実装

### 5-1. 天気アプリ

```tsx
'use client'

import { useState } from 'react';

interface WeatherData {
  name: string;
  main: {
    temp: number;
    humidity: number;
  };
  weather: Array<{
    main: string;
    description: string;
  }>;
}

export default function WeatherApp() {
  const [city, setCity] = useState('');
  const [weather, setWeather] = useState<WeatherData | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  const fetchWeather = async () => {
    if (!city.trim()) return;

    setLoading(true);
    setError('');

    try {
      const API_KEY = 'YOUR_API_KEY';
      const res = await fetch(
        `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}&units=metric&lang=ja`
      );

      if (!res.ok) {
        throw new Error('都市が見つかりません');
      }

      const data = await res.json();
      setWeather(data);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'エラーが発生しました');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-400 to-blue-600 flex items-center justify-center p-4">
      <div className="bg-white rounded-lg shadow-2xl p-8 w-full max-w-md">
        <h1 className="text-3xl font-bold mb-6 text-center">天気予報</h1>

        <div className="flex gap-2 mb-6">
          <input
            type="text"
            value={city}
            onChange={(e) => setCity(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && fetchWeather()}
            placeholder="都市名を入力"
            className="flex-1 px-4 py-2 border rounded"
          />
          <button
            onClick={fetchWeather}
            disabled={loading}
            className="px-6 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:opacity-50"
          >
            {loading ? '...' : '検索'}
          </button>
        </div>

        {error && (
          <div className="bg-red-100 text-red-700 p-4 rounded mb-4">
            {error}
          </div>
        )}

        {weather && (
          <div className="text-center">
            <h2 className="text-2xl font-bold mb-2">{weather.name}</h2>
            <div className="text-6xl font-bold mb-4">
              {Math.round(weather.main.temp)}°C
            </div>
            <p className="text-xl text-gray-600 mb-2">
              {weather.weather[0].description}
            </p>
            <p className="text-gray-500">
              湿度: {weather.main.humidity}%
            </p>
          </div>
        )}
      </div>
    </div>
  );
}
```

---

## ミニ課題

### 課題1: 検索履歴機能を追加

過去に検索した都市の履歴を表示する機能を追加してください。

### 課題2: お気に入り機能

都市をお気に入りに登録できる機能を追加してください。

---

## よくあるエラーと解決策

### エラー1: CORS エラー

**原因**: APIがCORSを許可していない

**解決策**: Next.js API Routesを使う

```typescript
// app/api/weather/route.ts
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const city = searchParams.get('city');

  const res = await fetch(`https://api.openweathermap.org/...`);
  const data = await res.json();

  return Response.json(data);
}
```

---

## まとめ

この章では以下のことを学びました：

- ✅ フォームバリデーション
- ✅ ローディング状態の管理
- ✅ エラーハンドリング
- ✅ API通信
- ✅ 実用的なWebサービスの作成

次の章では、Webサイトの公開方法を学びます。

## この章で習得すべきスキル

学習を完了したら、以下の項目をチェックしてください：

### 基礎知識の理解
- [ ] UXと技術実装の関係を理解している
- [ ] フォームの状態管理の複雑さを理解している
- [ ] 制御されたコンポーネントと非制御コンポーネントの違いを理解している
- [ ] クライアント側とサーバー側バリデーションの役割の違いを理解している
- [ ] 非同期処理の必要性を理解している

### フォーム処理
- [ ] useState でフォームデータを管理できる
- [ ] 入力値の変更を処理できる
- [ ] フォーム送信を処理できる
- [ ] バリデーションロジックを実装できる

### バリデーション
- [ ] 必須項目のチェックができる
- [ ] メールアドレスの形式チェックができる
- [ ] 文字数制限のチェックができる
- [ ] エラーメッセージを表示できる

### 非同期処理
- [ ] async/awaitを使ってAPIリクエストできる
- [ ] try-catch-finallyでエラーハンドリングできる
- [ ] Promiseの基本を理解している

### ローディング状態
- [ ] loadingステートを管理できる
- [ ] ローディングインジケーターを表示できる
- [ ] ボタンの disabled 状態を制御できる

### エラーハンドリング
- [ ] エラーステートを管理できる
- [ ] ユーザーフレンドリーなエラーメッセージを表示できる
- [ ] HTTPステータスコードに応じた処理ができる

### API通信
- [ ] fetch APIを使ってデータを取得できる
- [ ] POSTリクエストを送信できる
- [ ] レスポンスのJSONを解析できる

### 実践スキル
- [ ] お問い合わせフォームを実装できる
- [ ] カスタムフックを作成できる
- [ ] 簡単なWebサービス（天気アプリなど）を作成できる

### 次のステップへの準備
- [ ] デプロイの必要性を理解している
- [ ] 本番環境とローカル環境の違いを理解している

---

## 参考リンク

- [React Hook Form](https://react-hook-form.com/)
- [SWR](https://swr.vercel.app/) - データフェッチングライブラリ
