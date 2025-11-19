# 第12章: テスト入門

## 学習目標

この章では、フロントエンド開発におけるテストの基礎を学び、Jest と React Testing Library を使って実際にテストコードを書けるようになります。

- なぜテストが必要なのかを深く理解する
- テストの種類（単体テスト・統合テスト・E2Eテスト）を理解する
- Jest の基本的な使い方を学ぶ
- React Testing Library でコンポーネントをテストする
- テスト駆動開発（TDD）の考え方を理解する
- 実際のプロジェクトにテストを導入する

---

## 0. なぜテストが必要なのか

### 0-1. テストなしで開発すると何が起こるのか

**想像してください**: あなたが500行のコードを書いたとします。新しい機能を追加したら、既存の機能が動かなくなりました。でも、どこが壊れたのか分かりません...

**テストがない場合の典型的な問題**:

```
1. 新機能を追加
   ↓
2. 既存の機能が壊れる（気づかない）
   ↓
3. ユーザーが使って初めて問題に気づく
   ↓
4. 慌てて修正
   ↓
5. 修正したら別の場所が壊れる（無限ループ）
```

**実際の例**:

```typescript
// ログイン機能を実装
function login(username: string, password: string) {
  if (username && password) {
    return true;
  }
  return false;
}

// 後日、パスワードの長さチェックを追加
function login(username: string, password: string) {
  if (username && password && password.length >= 8) {
    return true;
  }
  return false;
}

// 問題: 既存のユーザーが突然ログインできなくなる！
// でも、テストがなければこの変更の影響に気づかない...
```

### 0-2. テストがあると何が変わるのか

**テストがある場合**:

```
1. 新機能を追加
   ↓
2. テストを実行（自動）
   ↓
3. 既存の機能が壊れていることに即座に気づく
   ↓
4. コードを修正
   ↓
5. テストが全て通る → 安心してデプロイ
```

**テストコードの例**:

```typescript
// login.test.ts
describe('login function', () => {
  test('正しいユーザー名とパスワードでログインできる', () => {
    const result = login('user123', 'pass1234');
    expect(result).toBe(true);
  });

  test('既存ユーザーのパスワード（7文字）でもログインできる', () => {
    const result = login('olduser', 'pass123'); // 7文字
    expect(result).toBe(true); // このテストが失敗 → バグに気づく！
  });
});
```

### 0-3. テストの具体的なメリット

**1. バグを早期発見できる**

- コードを書いた直後にバグを見つけられる
- ユーザーに届く前に問題を修正できる
- 修正コストが大幅に減る（早期発見は10倍以上安い）

**2. リファクタリングが安心してできる**

```typescript
// Before: 読みにくいコード
function calc(a: number, b: number, op: string) {
  if (op === '+') return a + b;
  if (op === '-') return a - b;
  if (op === '*') return a * b;
  if (op === '/') return a / b;
  return 0;
}

// After: きれいなコード（テストがあるから安心して書き換えられる）
const operations = {
  '+': (a: number, b: number) => a + b,
  '-': (a: number, b: number) => a - b,
  '*': (a: number, b: number) => a * b,
  '/': (a: number, b: number) => a / b,
};

function calc(a: number, b: number, op: keyof typeof operations) {
  return operations[op]?.(a, b) ?? 0;
}

// テストがあれば、リファクタリング後も正しく動くか確認できる
```

**3. ドキュメントになる**

テストコードは「このコードがどう動くべきか」を示す生きたドキュメントです。

```typescript
// この関数の使い方が分からない？ → テストを見れば分かる
describe('formatDate', () => {
  test('日付を YYYY-MM-DD 形式にフォーマットする', () => {
    const result = formatDate(new Date('2024-01-15'));
    expect(result).toBe('2024-01-15');
  });

  test('null の場合は空文字を返す', () => {
    const result = formatDate(null);
    expect(result).toBe('');
  });
});
```

**4. チーム開発がスムーズになる**

- 他の人が書いたコードを安心して変更できる
- 「このコードを変えたら何が壊れるか分からない...」という恐怖から解放される
- コードレビューが楽になる（テストがあれば動作を確認できる）

### 0-4. テストのコスト vs メリット

**「テストを書く時間がもったいない」という疑問**

これは初心者によくある誤解です。実際は：

**テストなしの場合**:

```
実装: 2時間
デバッグ: 3時間（手動で確認、バグ修正、再確認）
リファクタリング: できない（壊れるのが怖い）
──────────────
合計: 5時間+ （将来のバグ対応は含まず）
```

**テストありの場合**:

```
実装: 2時間
テスト作成: 1時間
デバッグ: 0.5時間（テストが失敗箇所を教えてくれる）
リファクタリング: 安心してできる（テストが保証）
──────────────
合計: 3.5時間 （将来のバグも減る）
```

**重要な事実**: プロの開発現場では、テストがないコードは「未完成」とみなされます。

### 0-5. どのくらいテストを書くべきか

**初心者の目標**:

- ✅ 重要な機能には必ずテストを書く
- ✅ バグを見つけたら、そのバグを再現するテストを書く
- ⚠️ 100%のカバレッジを目指す必要はない（費用対効果が悪い）

**優先度の高いテスト**:

1. **ビジネスロジック**: ログイン、決済、データ計算など
2. **よく使われる機能**: ボタン、フォーム、ナビゲーション
3. **複雑な処理**: 条件分岐が多い、バグが起きやすい部分

**優先度の低いテスト**:

- シンプルすぎる関数（`add(a, b) { return a + b }` など）
- UIの細かい見た目（色、余白など）

---

## 1. テストの種類を理解しよう

### 1-1. テストピラミッド

テストには3つの主要な種類があり、ピラミッド型の比率で書くのが理想的です。

```
        ▲
       ╱ ╲
      ╱ E2E╲     ← 少ない（遅い、脆い、コストが高い）
     ╱───────╲
    ╱ 統合テスト ╲   ← 中程度
   ╱─────────╲
  ╱  単体テスト   ╲  ← 多い（速い、安定、書きやすい）
 ╱───────────╲
```

### 1-2. 単体テスト（Unit Test）

**何をテストするのか**: 1つの関数やコンポーネントを「単独で」テストする

**例**: 計算機の「足し算関数」だけをテストする

```typescript
// add.ts
export function add(a: number, b: number): number {
  return a + b;
}

// add.test.ts
import { add } from './add';

describe('add 関数', () => {
  test('2 + 3 = 5 になる', () => {
    expect(add(2, 3)).toBe(5);
  });

  test('負の数も計算できる', () => {
    expect(add(-1, -2)).toBe(-3);
  });

  test('小数も計算できる', () => {
    expect(add(0.1, 0.2)).toBeCloseTo(0.3);
  });
});
```

**メリット**:
- ✅ 高速（1テスト 1ミリ秒以下）
- ✅ 問題箇所を特定しやすい
- ✅ 書きやすい

**いつ書くか**:
- 複雑なロジックがある関数
- バグが起きやすい計算処理
- 再利用される共通関数

### 1-3. 統合テスト（Integration Test）

**何をテストするのか**: 複数のコンポーネントや関数が「連携して」正しく動くかをテストする

**例**: フォームコンポーネント全体をテストする

```typescript
// ContactForm.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import ContactForm from './ContactForm';

describe('ContactForm コンポーネント', () => {
  test('名前とメールを入力して送信できる', async () => {
    render(<ContactForm />);

    // 入力フィールドを見つける
    const nameInput = screen.getByLabelText('お名前');
    const emailInput = screen.getByLabelText('メールアドレス');
    const submitButton = screen.getByRole('button', { name: '送信' });

    // 値を入力
    fireEvent.change(nameInput, { target: { value: '山田太郎' } });
    fireEvent.change(emailInput, { target: { value: 'yamada@example.com' } });

    // 送信ボタンをクリック
    fireEvent.click(submitButton);

    // 成功メッセージが表示される
    expect(await screen.findByText('送信しました')).toBeInTheDocument();
  });
});
```

**メリット**:
- ✅ 実際のユーザー操作に近い
- ✅ コンポーネント間の連携バグを見つけられる

**いつ書くか**:
- フォーム全体の動作
- ページ内の複数コンポーネントの連携
- API通信を含む処理

### 1-4. E2Eテスト（End-to-End Test）

**何をテストするのか**: ユーザーが実際に操作するように、アプリ全体をテストする

**例**: ログインから商品購入までの一連の流れをテストする

```typescript
// e2e/purchase.spec.ts (Playwright の例)
import { test, expect } from '@playwright/test';

test('商品を購入できる', async ({ page }) => {
  // 1. トップページにアクセス
  await page.goto('https://example.com');

  // 2. ログイン
  await page.click('text=ログイン');
  await page.fill('input[name="email"]', 'user@example.com');
  await page.fill('input[name="password"]', 'password123');
  await page.click('button[type="submit"]');

  // 3. 商品を探す
  await page.fill('input[placeholder="商品を検索"]', 'ノートPC');
  await page.press('input[placeholder="商品を検索"]', 'Enter');

  // 4. 商品をカートに入れる
  await page.click('text=MacBook Pro >> xpath=../.. >> text=カートに入れる');

  // 5. 購入手続き
  await page.click('text=購入手続きへ');
  await page.click('text=注文を確定');

  // 6. 完了画面を確認
  await expect(page.locator('text=ご注文ありがとうございます')).toBeVisible();
});
```

**メリット**:
- ✅ ユーザー視点でテストできる
- ✅ 本番環境に近い状態でテストできる

**デメリット**:
- ❌ 遅い（1テスト 10秒〜数分）
- ❌ 不安定（ネットワークやタイミングで失敗する）
- ❌ メンテナンスが大変

**いつ書くか**:
- 重要なユーザーフロー（ログイン、購入、登録）
- リリース前の最終確認

### 1-5. フロントエンドで重視すべきテスト

**このコースでは主に「統合テスト」を学びます**:

理由:
1. **単体テスト**: シンプルな関数が少ない（Reactはコンポーネント中心）
2. **統合テスト**: Reactコンポーネントのテストに最適 ← **ここが重要！**
3. **E2Eテスト**: 高度で、初心者には難しい（別の章で学ぶ）

---

## 2. Jest の基本

### 2-1. Jest とは

**Jest** は Facebook が開発したJavaScriptのテストフレームワークです。

**なぜ Jest なのか**:

- ✅ **設定がほぼ不要**: インストールするだけで使える
- ✅ **高速**: 並列でテストを実行
- ✅ **多機能**: モック、スナップショット、カバレッジなど全部入り
- ✅ **React と相性抜群**: React Testing Library と一緒に使う

### 2-2. Jest のインストール

```bash
# Next.js プロジェクトで Jest をセットアップ
npm install --save-dev jest @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom

# TypeScript も使う場合
npm install --save-dev @types/jest
```

### 2-3. Jest の設定

**jest.config.js** を作成:

```javascript
// jest.config.js
const nextJest = require('next/jest')

const createJestConfig = nextJest({
  // Next.js アプリの場所
  dir: './',
})

const customJestConfig = {
  // テストファイルのパターン
  testMatch: ['**/__tests__/**/*.[jt]s?(x)', '**/?(*.)+(spec|test).[jt]s?(x)'],

  // セットアップファイル
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],

  // テスト環境（ブラウザをシミュレート）
  testEnvironment: 'jest-environment-jsdom',
}

module.exports = createJestConfig(customJestConfig)
```

**jest.setup.js** を作成:

```javascript
// jest.setup.js
import '@testing-library/jest-dom'
```

**package.json** にテストコマンドを追加:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch"
  }
}
```

### 2-4. Jest の基本構文

**describe**: テストのグループ化

```typescript
describe('電卓アプリ', () => {
  // この中に関連するテストを書く
});
```

**test（または it）**: 1つのテストケース

```typescript
test('2 + 2 は 4 になる', () => {
  expect(2 + 2).toBe(4);
});
```

**expect**: 期待する結果を検証

```typescript
expect(実際の値).toBe(期待する値);
```

### 2-5. よく使う expect マッチャー

```typescript
// 値の比較
expect(2 + 2).toBe(4);              // 厳密等価（===）
expect({ a: 1 }).toEqual({ a: 1 }); // 深い等価（オブジェクトの中身を比較）

// 真偽値
expect(true).toBeTruthy();   // true または true的な値
expect(false).toBeFalsy();   // false または false的な値
expect(value).toBeDefined(); // undefined ではない
expect(value).toBeNull();    // null

// 数値
expect(10).toBeGreaterThan(5);        // 10 > 5
expect(5).toBeLessThan(10);           // 5 < 10
expect(0.1 + 0.2).toBeCloseTo(0.3);   // 小数の比較（誤差を考慮）

// 文字列
expect('Hello World').toMatch(/World/);    // 正規表現にマッチ
expect('Hello').toContain('ell');          // 部分文字列を含む

// 配列
expect([1, 2, 3]).toContain(2);            // 配列に含まれる
expect([1, 2, 3]).toHaveLength(3);         // 配列の長さ

// 例外
expect(() => {
  throw new Error('エラー');
}).toThrow();                              // エラーが投げられる
expect(() => {
  throw new Error('Invalid');
}).toThrow('Invalid');                     // 特定のエラーメッセージ
```

### 2-6. 実践例: シンプルな関数のテスト

```typescript
// utils/string.ts
export function capitalize(str: string): string {
  if (!str) return '';
  return str.charAt(0).toUpperCase() + str.slice(1);
}

export function truncate(str: string, maxLength: number): string {
  if (str.length <= maxLength) return str;
  return str.slice(0, maxLength) + '...';
}
```

```typescript
// utils/string.test.ts
import { capitalize, truncate } from './string';

describe('string ユーティリティ', () => {
  describe('capitalize', () => {
    test('先頭文字を大文字にする', () => {
      expect(capitalize('hello')).toBe('Hello');
    });

    test('すでに大文字の場合はそのまま', () => {
      expect(capitalize('Hello')).toBe('Hello');
    });

    test('空文字の場合は空文字を返す', () => {
      expect(capitalize('')).toBe('');
    });

    test('1文字の場合も動作する', () => {
      expect(capitalize('a')).toBe('A');
    });
  });

  describe('truncate', () => {
    test('文字列を指定した長さで切り取る', () => {
      expect(truncate('Hello World', 5)).toBe('Hello...');
    });

    test('短い文字列はそのまま返す', () => {
      expect(truncate('Hi', 10)).toBe('Hi');
    });

    test('ちょうどの長さならそのまま返す', () => {
      expect(truncate('Hello', 5)).toBe('Hello');
    });
  });
});
```

**テストを実行**:

```bash
npm test
```

**出力例**:

```
PASS  utils/string.test.ts
  string ユーティリティ
    capitalize
      ✓ 先頭文字を大文字にする (2 ms)
      ✓ すでに大文字の場合はそのまま (1 ms)
      ✓ 空文字の場合は空文字を返す
      ✓ 1文字の場合も動作する (1 ms)
    truncate
      ✓ 文字列を指定した長さで切り取る (1 ms)
      ✓ 短い文字列はそのまま返す
      ✓ ちょうどの長さならそのまま返す (1 ms)

Test Suites: 1 passed, 1 total
Tests:       7 passed, 7 total
Time:        1.234 s
```

---

## 3. React Testing Library

### 3-1. React Testing Library とは

**React Testing Library** は、Reactコンポーネントを「ユーザーの視点」でテストするためのライブラリです。

**重要な哲学**:

> "The more your tests resemble the way your software is used, the more confidence they can give you."
>
> （テストが実際の使われ方に近いほど、信頼性が高まる）

**具体的には**:

❌ **避けるべき**: 内部実装に依存するテスト

```typescript
// 悪い例
expect(component.state.count).toBe(5); // state の中身を直接確認
```

✅ **推奨**: ユーザーが見るものをテストする

```typescript
// 良い例
expect(screen.getByText('カウント: 5')).toBeInTheDocument(); // 画面に表示される内容を確認
```

### 3-2. 基本的な使い方

**コンポーネントの例**:

```typescript
// components/Counter.tsx
'use client';

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>カウント: {count}</p>
      <button onClick={() => setCount(count + 1)}>増やす</button>
      <button onClick={() => setCount(count - 1)}>減らす</button>
      <button onClick={() => setCount(0)}>リセット</button>
    </div>
  );
}
```

**テストコード**:

```typescript
// components/Counter.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import Counter from './Counter';

describe('Counter コンポーネント', () => {
  test('初期値は 0 で表示される', () => {
    render(<Counter />);
    expect(screen.getByText('カウント: 0')).toBeInTheDocument();
  });

  test('「増やす」ボタンをクリックするとカウントが増える', () => {
    render(<Counter />);

    const incrementButton = screen.getByRole('button', { name: '増やす' });
    fireEvent.click(incrementButton);

    expect(screen.getByText('カウント: 1')).toBeInTheDocument();
  });

  test('「減らす」ボタンをクリックするとカウントが減る', () => {
    render(<Counter />);

    const decrementButton = screen.getByRole('button', { name: '減らす' });
    fireEvent.click(decrementButton);

    expect(screen.getByText('カウント: -1')).toBeInTheDocument();
  });

  test('「リセット」ボタンをクリックすると 0 に戻る', () => {
    render(<Counter />);

    // まず増やす
    const incrementButton = screen.getByRole('button', { name: '増やす' });
    fireEvent.click(incrementButton);
    fireEvent.click(incrementButton);
    expect(screen.getByText('カウント: 2')).toBeInTheDocument();

    // リセット
    const resetButton = screen.getByRole('button', { name: 'リセット' });
    fireEvent.click(resetButton);
    expect(screen.getByText('カウント: 0')).toBeInTheDocument();
  });
});
```

### 3-3. 要素を取得する方法

**優先順位順に説明します**（上から順に使うべき）:

**1. getByRole（最優先）**

```typescript
// ボタンを見つける
screen.getByRole('button', { name: '送信' });

// 見出しを見つける
screen.getByRole('heading', { name: 'ようこそ' });

// テキストボックスを見つける
screen.getByRole('textbox', { name: 'メールアドレス' });
```

**よく使う role**:
- `button`: ボタン
- `heading`: 見出し（h1〜h6）
- `textbox`: input type="text"
- `checkbox`: チェックボックス
- `link`: リンク（a タグ）
- `img`: 画像

**2. getByLabelText（フォーム要素）**

```typescript
// <label>お名前</label><input />
screen.getByLabelText('お名前');
```

**3. getByPlaceholderText**

```typescript
// <input placeholder="メールアドレスを入力" />
screen.getByPlaceholderText('メールアドレスを入力');
```

**4. getByText（テキストで検索）**

```typescript
// <p>こんにちは</p>
screen.getByText('こんにちは');

// 部分一致
screen.getByText(/こんにちは/);
```

**5. getByTestId（最終手段）**

```typescript
// <div data-testid="my-component">...</div>
screen.getByTestId('my-component');
```

⚠️ **注意**: `getByTestId` は最後の手段です。ユーザーには見えない属性なので、できるだけ避けましょう。

### 3-4. クエリの種類

**getBy**: 要素が1つ見つかることを期待（見つからないとエラー）

```typescript
screen.getByText('ログイン'); // 見つからないとエラー
```

**queryBy**: 要素が存在しないことを確認したい時

```typescript
expect(screen.queryByText('エラーメッセージ')).not.toBeInTheDocument();
```

**findBy**: 非同期で要素が表示されるのを待つ

```typescript
// API呼び出し後に表示される要素
const message = await screen.findByText('読み込み完了');
expect(message).toBeInTheDocument();
```

**getAllBy**: 複数の要素を取得

```typescript
const buttons = screen.getAllByRole('button');
expect(buttons).toHaveLength(3);
```

### 3-5. ユーザーイベントのシミュレーション

**fireEvent vs userEvent**:

- `fireEvent`: 低レベルなDOMイベント
- `userEvent`: 実際のユーザー操作に近い（推奨）

```bash
npm install --save-dev @testing-library/user-event
```

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('ユーザー操作のテスト', async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  // テキスト入力（より実際に近い）
  await user.type(screen.getByLabelText('メールアドレス'), 'user@example.com');

  // クリック
  await user.click(screen.getByRole('button', { name: 'ログイン' }));
});
```

### 3-6. フォームのテスト

```typescript
// components/LoginForm.tsx
'use client';

import { useState } from 'react';

export default function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [success, setSuccess] = useState(false);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();

    if (!email || !password) {
      setError('メールアドレスとパスワードを入力してください');
      return;
    }

    if (password.length < 8) {
      setError('パスワードは8文字以上にしてください');
      return;
    }

    setError('');
    setSuccess(true);
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="email">メールアドレス</label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
        />
      </div>

      <div>
        <label htmlFor="password">パスワード</label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />
      </div>

      {error && <p role="alert">{error}</p>}
      {success && <p>ログインしました</p>}

      <button type="submit">ログイン</button>
    </form>
  );
}
```

```typescript
// components/LoginForm.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import LoginForm from './LoginForm';

describe('LoginForm コンポーネント', () => {
  test('正しい入力でログインできる', async () => {
    const user = userEvent.setup();
    render(<LoginForm />);

    await user.type(screen.getByLabelText('メールアドレス'), 'user@example.com');
    await user.type(screen.getByLabelText('パスワード'), 'password123');
    await user.click(screen.getByRole('button', { name: 'ログイン' }));

    expect(screen.getByText('ログインしました')).toBeInTheDocument();
  });

  test('空の入力でエラーが表示される', async () => {
    const user = userEvent.setup();
    render(<LoginForm />);

    await user.click(screen.getByRole('button', { name: 'ログイン' }));

    expect(screen.getByRole('alert')).toHaveTextContent(
      'メールアドレスとパスワードを入力してください'
    );
  });

  test('パスワードが短いとエラーが表示される', async () => {
    const user = userEvent.setup();
    render(<LoginForm />);

    await user.type(screen.getByLabelText('メールアドレス'), 'user@example.com');
    await user.type(screen.getByLabelText('パスワード'), 'short');
    await user.click(screen.getByRole('button', { name: 'ログイン' }));

    expect(screen.getByRole('alert')).toHaveTextContent(
      'パスワードは8文字以上にしてください'
    );
  });
});
```

---

## 4. 非同期処理のテスト

### 4-1. なぜ非同期テストが必要なのか

実際のアプリでは、API呼び出しなどの非同期処理が必須です。

```typescript
// components/UserProfile.tsx
'use client';

import { useState, useEffect } from 'react';

type User = {
  id: number;
  name: string;
  email: string;
};

export default function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then((res) => {
        if (!res.ok) throw new Error('ユーザーが見つかりません');
        return res.json();
      })
      .then((data) => {
        setUser(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.message);
        setLoading(false);
      });
  }, [userId]);

  if (loading) return <p>読み込み中...</p>;
  if (error) return <p role="alert">{error}</p>;
  if (!user) return null;

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

### 4-2. モック（Mock）を使ったテスト

**モック**: 本物のAPIの代わりに、テスト用の偽のレスポンスを返す仕組み

```typescript
// components/UserProfile.test.tsx
import { render, screen } from '@testing-library/react';
import UserProfile from './UserProfile';

// グローバルの fetch をモック化
global.fetch = jest.fn();

describe('UserProfile コンポーネント', () => {
  beforeEach(() => {
    // 各テストの前にモックをリセット
    (fetch as jest.Mock).mockClear();
  });

  test('ユーザー情報を表示する', async () => {
    // モックのレスポンスを設定
    (fetch as jest.Mock).mockResolvedValueOnce({
      ok: true,
      json: async () => ({
        id: 1,
        name: '山田太郎',
        email: 'yamada@example.com',
      }),
    });

    render(<UserProfile userId={1} />);

    // 最初はローディング表示
    expect(screen.getByText('読み込み中...')).toBeInTheDocument();

    // ユーザー情報が表示されるまで待つ
    expect(await screen.findByText('山田太郎')).toBeInTheDocument();
    expect(screen.getByText('yamada@example.com')).toBeInTheDocument();
  });

  test('エラーが発生した場合はエラーメッセージを表示', async () => {
    // エラーをモック
    (fetch as jest.Mock).mockResolvedValueOnce({
      ok: false,
    });

    render(<UserProfile userId={999} />);

    // エラーメッセージが表示される
    expect(
      await screen.findByRole('alert')
    ).toHaveTextContent('ユーザーが見つかりません');
  });
});
```

### 4-3. waitFor を使った待機

```typescript
import { render, screen, waitFor } from '@testing-library/react';

test('条件が満たされるまで待つ', async () => {
  render(<AsyncComponent />);

  await waitFor(() => {
    expect(screen.getByText('完了')).toBeInTheDocument();
  });
});
```

---

## 5. テスト駆動開発（TDD）

### 5-1. TDDとは

**Test-Driven Development**: テストを先に書いて、それから実装するアプローチ

**流れ**:

```
1. Red（失敗するテストを書く）
   ↓
2. Green（テストが通る最小限のコードを書く）
   ↓
3. Refactor（コードをきれいにする）
   ↓
   1に戻る（次の機能）
```

### 5-2. TDD の実践例

**要件**: 「パスワード強度チェッカー」を作る

**ステップ1: テストを先に書く（Red）**

```typescript
// utils/password.test.ts
import { checkPasswordStrength } from './password';

describe('checkPasswordStrength', () => {
  test('8文字未満は弱い', () => {
    expect(checkPasswordStrength('short')).toBe('弱い');
  });
});
```

**実行**: ❌ テストが失敗する（関数がまだ存在しない）

**ステップ2: 最小限の実装（Green）**

```typescript
// utils/password.ts
export function checkPasswordStrength(password: string): string {
  if (password.length < 8) return '弱い';
  return '強い';
}
```

**実行**: ✅ テストが通る

**ステップ3: 次のテストを追加（Red）**

```typescript
test('8文字以上で数字を含むと普通', () => {
  expect(checkPasswordStrength('password123')).toBe('普通');
});
```

**実行**: ❌ テストが失敗する

**ステップ4: 実装を追加（Green）**

```typescript
export function checkPasswordStrength(password: string): string {
  if (password.length < 8) return '弱い';

  const hasNumber = /\d/.test(password);
  if (hasNumber) return '普通';

  return '弱い';
}
```

**ステップ5: さらにテストを追加して進める**

```typescript
test('8文字以上で数字と記号を含むと強い', () => {
  expect(checkPasswordStrength('Pass@123')).toBe('強い');
});
```

**最終的な実装**:

```typescript
export function checkPasswordStrength(password: string): string {
  if (password.length < 8) return '弱い';

  const hasNumber = /\d/.test(password);
  const hasSymbol = /[!@#$%^&*]/.test(password);
  const hasUpperCase = /[A-Z]/.test(password);

  if (hasNumber && hasSymbol && hasUpperCase) return '強い';
  if (hasNumber) return '普通';

  return '弱い';
}
```

### 5-3. TDD のメリット

1. **設計が良くなる**: テストしやすいコードは良いコード
2. **バグが少ない**: 実装前にテストがあるのでバグが混入しにくい
3. **リファクタリングが安心**: テストがあるので大胆に改善できる

---

## 6. カバレッジ（Coverage）

### 6-1. カバレッジとは

**コードカバレッジ**: テストがコードの何%をカバーしているかを示す指標

```bash
# カバレッジを測定
npm test -- --coverage
```

**出力例**:

```
--------------------|---------|----------|---------|---------|
File                | % Stmts | % Branch | % Funcs | % Lines |
--------------------|---------|----------|---------|---------|
All files           |   85.71 |    83.33 |     100 |   85.71 |
 utils              |   85.71 |    83.33 |     100 |   85.71 |
  password.ts       |   85.71 |    83.33 |     100 |   85.71 |
--------------------|---------|----------|---------|---------|
```

**各指標の意味**:

- **Stmts (Statements)**: 全ての文がテストされたか
- **Branch**: 全ての条件分岐がテストされたか
- **Funcs (Functions)**: 全ての関数がテストされたか
- **Lines**: 全ての行がテストされたか

### 6-2. カバレッジの目標

**一般的な目標**:

- ✅ 80%以上: 良い
- ⚠️ 50-80%: 改善の余地あり
- ❌ 50%未満: もっとテストを書くべき

**ただし**:

- ⚠️ 100%を目指す必要はない（費用対効果が悪い）
- ⚠️ カバレッジが高い = 良いテストとは限らない
- ✅ 重要な部分が確実にテストされていることが大事

---

## 7. テストのベストプラクティス

### 7-1. テストの原則（AAA パターン）

```typescript
test('説明', () => {
  // Arrange（準備）: テストに必要なものを用意
  const user = userEvent.setup();
  render(<Counter />);

  // Act（実行）: テスト対象の操作を実行
  const button = screen.getByRole('button', { name: '増やす' });
  user.click(button);

  // Assert（検証）: 期待する結果を確認
  expect(screen.getByText('カウント: 1')).toBeInTheDocument();
});
```

### 7-2. 良いテストの特徴

**1. 独立している**

```typescript
// ❌ 悪い例: テスト間で状態を共有
let counter = 0;

test('増やす', () => {
  counter++;
  expect(counter).toBe(1);
});

test('減らす', () => {
  counter--; // 前のテストに依存している！
  expect(counter).toBe(0);
});

// ✅ 良い例: 各テストが独立
test('増やす', () => {
  const counter = 0;
  const result = counter + 1;
  expect(result).toBe(1);
});

test('減らす', () => {
  const counter = 0;
  const result = counter - 1;
  expect(result).toBe(-1);
});
```

**2. 高速である**

```typescript
// ❌ 遅い
test('遅いテスト', async () => {
  await new Promise(resolve => setTimeout(resolve, 5000)); // 5秒待つ
  expect(true).toBe(true);
});

// ✅ 速い（モックを使う）
test('速いテスト', async () => {
  jest.useFakeTimers();
  // タイマーを即座に進める
  jest.advanceTimersByTime(5000);
  expect(true).toBe(true);
  jest.useRealTimers();
});
```

**3. 明確な説明がある**

```typescript
// ❌ 悪い例
test('test1', () => { ... });

// ✅ 良い例
test('空のパスワードでログインするとエラーメッセージが表示される', () => { ... });
```

### 7-3. 避けるべきアンチパターン

**1. テストのためにコードを変更する**

```typescript
// ❌ 悪い例
export function processData(data: string, isTest = false) {
  if (isTest) {
    // テスト用の特別な処理
  }
  // 通常の処理
}

// ✅ 良い例: 依存性の注入を使う
export function processData(data: string, logger = console) {
  logger.log('処理中...');
  // 処理
}
```

**2. 実装の詳細をテストする**

```typescript
// ❌ 悪い例: クラス名をテスト
expect(button.className).toBe('btn-primary');

// ✅ 良い例: ユーザーが見るものをテスト
expect(button).toHaveStyle({ backgroundColor: 'blue' });
```

---

## まとめ

この章では、フロントエンドテストの基礎を学びました。

**重要なポイント**:

1. **テストはバグを防ぐ保険**: 初期コストはかかるが、長期的には時間と費用を節約できる
2. **ユーザー視点でテストする**: 実装の詳細ではなく、ユーザーが見るものをテスト
3. **テストピラミッド**: 単体テスト（多）> 統合テスト（中）> E2Eテスト（少）
4. **Jest + React Testing Library**: フロントエンドテストの標準的な組み合わせ
5. **カバレッジは目安**: 100%を目指すより、重要な部分を確実にテストする

次の章では、Webサイトのパフォーマンス最適化について学び、高速で快適なユーザー体験を提供する方法を習得します。

## この章で習得すべきスキル

学習を完了したら、以下の項目をチェックしてください:

### 基礎知識の理解
- [ ] なぜテストが必要なのかを説明できる
- [ ] テストがないとどんな問題が起きるかを理解している
- [ ] テストピラミッドの概念を理解している
- [ ] 単体テスト・統合テスト・E2Eテストの違いを理解している
- [ ] React Testing Libraryの哲学（ユーザー視点）を理解している

### Jest の基本
- [ ] Jest をインストール・設定できる
- [ ] describe と test でテストを書ける
- [ ] expect とマッチャーを使って検証できる
- [ ] toBe, toEqual, toContain などの基本マッチャーを使える
- [ ] テストを実行して結果を確認できる

### React Testing Library
- [ ] render() でコンポーネントをテストできる
- [ ] screen.getByRole() で要素を取得できる
- [ ] screen.getByText() でテキストを検索できる
- [ ] screen.getByLabelText() でフォーム要素を取得できる
- [ ] fireEvent でイベントをシミュレートできる
- [ ] userEvent を使ったより実際に近いテストができる

### コンポーネントのテスト
- [ ] シンプルなコンポーネントをテストできる
- [ ] ボタンクリックなどのイベント処理をテストできる
- [ ] フォームの入力と送信をテストできる
- [ ] バリデーションエラーの表示をテストできる
- [ ] 条件付きレンダリングをテストできる

### 非同期処理のテスト
- [ ] findBy を使って非同期要素の表示を待てる
- [ ] waitFor で条件が満たされるまで待てる
- [ ] fetch などのAPIをモック化できる
- [ ] ローディング状態をテストできる
- [ ] エラー状態をテストできる

### テストのベストプラクティス
- [ ] AAA パターン（Arrange-Act-Assert）を理解している
- [ ] 各テストが独立していることを確認できる
- [ ] 明確なテスト説明を書ける
- [ ] 実装の詳細ではなくユーザー視点でテストを書ける

### 実践スキル
- [ ] カウンターコンポーネントをテストできる
- [ ] ログインフォームをテストできる
- [ ] カバレッジを測定できる
- [ ] テスト結果を読んで問題を修正できる

### 次のステップへの準備
- [ ] TDD（テスト駆動開発）の流れを理解している
- [ ] テストとパフォーマンスの関係を理解している
- [ ] より高度なテスト（E2Eテストなど）への興味がある

## 参考リンク

- [Jest 公式ドキュメント](https://jestjs.io/)
- [React Testing Library 公式ドキュメント](https://testing-library.com/react)
- [Testing Library クエリの優先順位](https://testing-library.com/docs/queries/about/#priority)
- [Kent C. Dodds - Testing Implementation Details](https://kentcdodds.com/blog/testing-implementation-details)
