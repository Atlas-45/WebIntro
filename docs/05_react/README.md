# 第5章: React基礎

## 学習目標

Reactの基礎概念を理解し、本格的なToDoアプリを作成します。

- コンポーネント設計
- 状態管理（useState）
- 副作用（useEffect）
- カスタムフック
- コンポーネントの分割

**成果物**: 高機能ToDoアプリ

---

## 1. Reactの基本概念

### 1-1. コンポーネントとは

UIを部品（コンポーネント）として分割して管理します。

```tsx
// 関数コンポーネント
function Greeting({ name }: { name: string }) {
  return <h1>こんにちは、{name}さん</h1>;
}

// 使用例
<Greeting name="太郎" />
```

### 1-2. Props（プロパティ）

親から子へデータを渡します。

```tsx
interface CardProps {
  title: string;
  description: string;
  imageUrl?: string;
}

function Card({ title, description, imageUrl }: CardProps) {
  return (
    <div className="border rounded-lg p-4">
      {imageUrl && <img src={imageUrl} alt={title} />}
      <h2>{title}</h2>
      <p>{description}</p>
    </div>
  );
}
```

---

## 2. 状態管理（useState）

### 2-1. 基本的な使い方

```tsx
'use client'

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>カウント: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

### 2-2. オブジェクトと配列の状態

```tsx
// オブジェクト
const [user, setUser] = useState({ name: '', email: '' });
setUser({ ...user, name: '太郎' });

// 配列
const [items, setItems] = useState<string[]>([]);
setItems([...items, '新しいアイテム']);
setItems(items.filter((item, index) => index !== 0));
```

---

## 3. 副作用（useEffect）

### 3-1. 基本的な使い方

```tsx
import { useEffect, useState } from 'react';

export default function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);

    // クリーンアップ関数
    return () => clearInterval(interval);
  }, []); // 空配列 = マウント時のみ実行

  return <div>{seconds}秒経過</div>;
}
```

### 3-2. 依存配列

```tsx
useEffect(() => {
  console.log('countが変更されました');
}, [count]); // countが変わるたびに実行
```

---

## 4. カスタムフック

ロジックを再利用可能な形にします。

```tsx
// hooks/useLocalStorage.ts
import { useState, useEffect } from 'react';

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue;
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// 使用例
function TodoApp() {
  const [todos, setTodos] = useLocalStorage<Todo[]>('todos', []);
  // ...
}
```

---

## 5. 高機能ToDoアプリの実装

### プロジェクト構造

```
src/
├── app/
│   └── page.tsx
├── components/
│   ├── TodoList.tsx
│   ├── TodoItem.tsx
│   ├── TodoForm.tsx
│   └── TodoFilter.tsx
├── hooks/
│   └── useTodos.ts
└── types/
    └── todo.ts
```

### `types/todo.ts`

```typescript
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
  createdAt: Date;
  priority: 'low' | 'medium' | 'high';
}

export type FilterType = 'all' | 'active' | 'completed';
```

### `hooks/useTodos.ts`

```typescript
import { useState } from 'react';
import { Todo } from '@/types/todo';

export function useTodos() {
  const [todos, setTodos] = useState<Todo[]>([]);

  const addTodo = (title: string, priority: Todo['priority'] = 'medium') => {
    const newTodo: Todo = {
      id: Date.now(),
      title,
      completed: false,
      createdAt: new Date(),
      priority
    };
    setTodos([...todos, newTodo]);
  };

  const toggleTodo = (id: number) => {
    setTodos(todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ));
  };

  const deleteTodo = (id: number) => {
    setTodos(todos.filter(todo => todo.id !== id));
  };

  const updateTodo = (id: number, updates: Partial<Todo>) => {
    setTodos(todos.map(todo =>
      todo.id === id ? { ...todo, ...updates } : todo
    ));
  };

  return {
    todos,
    addTodo,
    toggleTodo,
    deleteTodo,
    updateTodo
  };
}
```

---

## ミニ課題

### 課題1: 編集機能を追加

ToDoをダブルクリックで編集できるようにしてください。

### 課題2: ソート機能を追加

優先度や作成日でソートできるようにしてください。

<details>
<summary>解答例</summary>

```typescript
const sortedTodos = [...todos].sort((a, b) => {
  if (sortBy === 'priority') {
    const priorityOrder = { high: 0, medium: 1, low: 2 };
    return priorityOrder[a.priority] - priorityOrder[b.priority];
  }
  return b.createdAt.getTime() - a.createdAt.getTime();
});
```

</details>

---

## よくあるエラーと解決策

### エラー1: `Too many re-renders`

**原因**: 無限ループ

**解決策**:
```tsx
// ❌ 間違い
<button onClick={handleClick()}>

// ✅ 正しい
<button onClick={handleClick}>
<button onClick={() => handleClick()}>
```

### エラー2: `Cannot update during render`

**原因**: レンダリング中に状態を更新

**解決策**: useEffectを使う

---

## まとめ

この章では以下のことを学びました：

- ✅ Reactコンポーネントの基礎
- ✅ useState での状態管理
- ✅ useEffect での副作用処理
- ✅ カスタムフックの作成
- ✅ コンポーネント設計

次の章では、Next.jsの機能を学びます。

---

## 参考リンク

- [React公式ドキュメント](https://react.dev/)
- [React Hooks リファレンス](https://react.dev/reference/react)
