# 第4章: TypeScript入門 - サンプルコード

型安全なToDoアプリのサンプルです。

## プロジェクト構造

```
todo-app/
├── src/
│   ├── app/
│   │   └── page.tsx
│   ├── components/
│   │   └── TodoItem.tsx
│   └── types/
│       └── todo.ts
├── package.json
└── tsconfig.json
```

## セットアップ

```bash
npx create-next-app@latest todo-app
cd todo-app
npm run dev
```

## 完全なコード

詳細は `docs/04_ts/README.md` を参照してください。

## 学習ポイント

1. **型定義の分離**: `types/` ディレクトリで型を管理
2. **Propsの型**: コンポーネントのPropsに型を付ける
3. **Stateの型**: `useState<Type>()` で型を指定
4. **型の再利用**: インターフェースで型を共有
