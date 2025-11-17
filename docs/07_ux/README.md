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

---

## 参考リンク

- [React Hook Form](https://react-hook-form.com/)
- [SWR](https://swr.vercel.app/) - データフェッチングライブラリ
