# 第5章: React基礎 - サンプルコード

高機能ToDoアプリのサンプルです。

## 完全なプロジェクト構造

詳細は `docs/05_react/README.md` を参照してください。

## セットアップ

```bash
npx create-next-app@latest todo-app-advanced
cd todo-app-advanced
npm run dev
```

## 主要機能

- ToDoの追加・編集・削除
- 完了/未完了の切り替え
- フィルタリング（全て/未完了/完了）
- 優先度設定
- カスタムフック `useTodos`

## 学習ポイント

1. カスタムフックでロジックを分離
2. コンポーネントの責任を明確に分ける
3. TypeScriptで型安全性を確保
4. useEffectでのクリーンアップ
