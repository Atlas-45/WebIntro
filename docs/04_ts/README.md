# 第4章: TypeScript入門

## 学習目標

この章では、TypeScriptの基礎を学び、型安全なコンポーネントを作成します。

- TypeScriptの基本概念
- 型定義の方法
- インターフェースと型エイリアス
- ジェネリクス
- Next.jsでのTypeScript活用

**成果物**: 型安全なコンポーネント

---

## 1. TypeScriptとは

TypeScriptは、JavaScriptに「型」を追加した言語です。

**メリット**:
- バグを事前に発見できる
- エディタの補完が強力になる
- リファクタリングが安全
- コードの意図が明確になる

---

## 2. 基本的な型

### 2-1. プリミティブ型

```typescript
// 文字列
const name: string = "太郎";

// 数値
const age: number = 25;

// 真偽値
const isActive: boolean = true;

// null と undefined
const empty: null = null;
const notDefined: undefined = undefined;

// 型推論（自動で型を判定）
const message = "こんにちは"; // string型と推論される
```

### 2-2. 配列とオブジェクト

```typescript
// 配列
const numbers: number[] = [1, 2, 3];
const fruits: Array<string> = ["apple", "banana"];

// タプル（固定長配列）
const tuple: [string, number] = ["太郎", 25];

// オブジェクト
const user: {
  name: string;
  age: number;
  email?: string; // ? は省略可能
} = {
  name: "太郎",
  age: 25
};
```

---

## 3. インターフェースと型エイリアス

### 3-1. インターフェース

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age?: number; // 省略可能
  readonly createdAt: Date; // 読み取り専用
}

const user: User = {
  id: 1,
  name: "太郎",
  email: "taro@example.com",
  createdAt: new Date()
};
```

### 3-2. 型エイリアス

```typescript
type Status = "active" | "inactive" | "pending"; // ユニオン型

type User = {
  id: number;
  name: string;
  status: Status;
};

const user: User = {
  id: 1,
  name: "太郎",
  status: "active"
};
```

### 3-3. インターフェース vs 型エイリアス

```typescript
// インターフェース: 拡張できる
interface Animal {
  name: string;
}

interface Dog extends Animal {
  breed: string;
}

// 型エイリアス: ユニオン型やタプルに便利
type ID = string | number;
type Point = [number, number];
```

---

## 4. 関数の型

### 4-1. 基本的な関数の型

```typescript
// 引数と戻り値の型
function add(a: number, b: number): number {
  return a + b;
}

// アロー関数
const multiply = (a: number, b: number): number => {
  return a * b;
};

// 型推論（戻り値の型は省略可能）
const subtract = (a: number, b: number) => a - b; // number型と推論される
```

### 4-2. オプション引数とデフォルト引数

```typescript
function greet(name: string, greeting?: string): string {
  return `${greeting || "こんにちは"}、${name}さん`;
}

function createUser(name: string, age: number = 20): User {
  return { name, age };
}
```

---

## 5. ジェネリクス

型を抽象化して再利用可能にします。

```typescript
// ジェネリック関数
function identity<T>(value: T): T {
  return value;
}

const num = identity<number>(42);
const str = identity<string>("hello");

// 配列のジェネリクス
function getFirstElement<T>(arr: T[]): T | undefined {
  return arr[0];
}

const firstNumber = getFirstElement([1, 2, 3]); // number型
const firstString = getFirstElement(["a", "b"]); // string型
```

---

## 6. Reactコンポーネントの型

### 6-1. Props の型定義

```typescript
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary";
  disabled?: boolean;
}

export function Button({ label, onClick, variant = "primary", disabled = false }: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={`px-4 py-2 rounded ${
        variant === "primary" ? "bg-blue-500" : "bg-gray-500"
      }`}
    >
      {label}
    </button>
  );
}
```

### 6-2. State の型

```typescript
'use client'

import { useState } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

export default function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState<boolean>(false);

  // ...
}
```

---

## 7. 実践: 型安全なToDoアプリ

### `types/todo.ts`

```typescript
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
  createdAt: Date;
}

export type TodoInput = Omit<Todo, 'id' | 'createdAt'>;

export type FilterType = 'all' | 'active' | 'completed';
```

### `components/TodoItem.tsx`

```typescript
import { Todo } from '@/types/todo';

interface TodoItemProps {
  todo: Todo;
  onToggle: (id: number) => void;
  onDelete: (id: number) => void;
}

export function TodoItem({ todo, onToggle, onDelete }: TodoItemProps) {
  return (
    <div className="flex items-center gap-3 p-3 border rounded">
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
      />
      <span className={todo.completed ? 'line-through text-gray-500' : ''}>
        {todo.title}
      </span>
      <button
        onClick={() => onDelete(todo.id)}
        className="ml-auto text-red-500"
      >
        削除
      </button>
    </div>
  );
}
```

### `app/page.tsx`

```typescript
'use client'

import { useState } from 'react';
import { Todo, FilterType } from '@/types/todo';
import { TodoItem } from '@/components/TodoItem';

export default function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [input, setInput] = useState('');
  const [filter, setFilter] = useState<FilterType>('all');

  const addTodo = () => {
    if (!input.trim()) return;

    const newTodo: Todo = {
      id: Date.now(),
      title: input,
      completed: false,
      createdAt: new Date()
    };

    setTodos([...todos, newTodo]);
    setInput('');
  };

  const toggleTodo = (id: number) => {
    setTodos(todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ));
  };

  const deleteTodo = (id: number) => {
    setTodos(todos.filter(todo => todo.id !== id));
  };

  const filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true;
  });

  return (
    <div className="min-h-screen bg-gray-100 py-8 px-4">
      <div className="max-w-2xl mx-auto bg-white rounded-lg shadow-lg p-6">
        <h1 className="text-3xl font-bold mb-6">ToDoアプリ</h1>

        <div className="flex gap-2 mb-6">
          <input
            type="text"
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && addTodo()}
            className="flex-1 px-4 py-2 border rounded"
            placeholder="新しいタスクを入力"
          />
          <button
            onClick={addTodo}
            className="px-6 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
          >
            追加
          </button>
        </div>

        <div className="flex gap-2 mb-4">
          {(['all', 'active', 'completed'] as FilterType[]).map((f) => (
            <button
              key={f}
              onClick={() => setFilter(f)}
              className={`px-4 py-2 rounded ${
                filter === f ? 'bg-blue-500 text-white' : 'bg-gray-200'
              }`}
            >
              {f === 'all' ? 'すべて' : f === 'active' ? '未完了' : '完了'}
            </button>
          ))}
        </div>

        <div className="space-y-2">
          {filteredTodos.map((todo) => (
            <TodoItem
              key={todo.id}
              todo={todo}
              onToggle={toggleTodo}
              onDelete={deleteTodo}
            />
          ))}
        </div>
      </div>
    </div>
  );
}
```

---

## ミニ課題

### 課題1: ユーザー管理機能を追加

ToDoに「担当者」フィールドを追加してください。

<details>
<summary>解答例</summary>

```typescript
// types/todo.ts
export interface Todo {
  id: number;
  title: string;
  completed: boolean;
  assignee?: string; // 追加
  createdAt: Date;
}
```

</details>

---

## よくあるエラーと解決策

### エラー1: `Type 'string' is not assignable to type 'number'`

**原因**: 型が一致しない

**解決策**: 型変換を行う
```typescript
const age: number = parseInt(ageString);
```

### エラー2: `Object is possibly 'undefined'`

**原因**: 値が undefined の可能性がある

**解決策**: オプショナルチェーンを使用
```typescript
const name = user?.name;
```

---

## まとめ

この章では以下のことを学びました：

- ✅ TypeScriptの基本的な型
- ✅ インターフェースと型エイリアス
- ✅ ジェネリクス
- ✅ Reactコンポーネントの型定義
- ✅ 型安全なToDoアプリの作成

次の章では、Reactの基礎をさらに深く学びます。

---

## 参考リンク

- [TypeScript公式ドキュメント](https://www.typescriptlang.org/docs/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
