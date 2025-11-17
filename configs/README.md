# ESLint & Prettier 設定ファイル

このディレクトリには、WebIntroコースで使用する推奨のESLint・Prettier設定が含まれています。

## 使い方

### 新しいNext.jsプロジェクトでの設定

#### 1. プロジェクトを作成

```bash
npx create-next-app@latest my-project
cd my-project
```

#### 2. 必要なパッケージをインストール

```bash
npm install --save-dev prettier eslint-config-prettier
```

#### 3. 設定ファイルをコピー

```bash
# ESLint設定
cp /path/to/WebIntro/configs/.eslintrc.json .

# Prettier設定
cp /path/to/WebIntro/configs/.prettierrc.json .
```

#### 4. package.jsonにスクリプトを追加

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "format": "prettier --write \"**/*.{js,jsx,ts,tsx,json,css,md}\""
  }
}
```

#### 5. フォーマットを実行

```bash
# コードのフォーマット
npm run format

# リントチェック
npm run lint
```

---

## VS Code 設定（推奨）

### 拡張機能のインストール

1. **ESLint** - Microsoft
2. **Prettier - Code formatter** - Prettier

### settings.json に追加

VS Codeの設定ファイル（`.vscode/settings.json`）に以下を追加：

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

---

## 設定の説明

### ESLint ルール

- `react/react-in-jsx-scope: off` - React 17+ では不要
- `@typescript-eslint/no-unused-vars: warn` - 未使用変数を警告
- `no-console: warn` - console.log は警告（error と warn は許可）

### Prettier ルール

- `semi: true` - セミコロンを使用
- `singleQuote: true` - シングルクォート使用
- `printWidth: 100` - 1行の最大文字数
- `tabWidth: 2` - インデント幅は2スペース

---

## トラブルシューティング

### ESLintとPrettierが競合する

`eslint-config-prettier` がインストールされているか確認してください。

```bash
npm install --save-dev eslint-config-prettier
```

### フォーマットが保存時に実行されない

1. Prettier拡張機能がインストールされているか確認
2. VS Codeの設定で `editor.formatOnSave: true` になっているか確認
3. VS Codeを再起動

### 既存コードを一括フォーマット

```bash
npm run format
```

---

## カスタマイズ

プロジェクトに応じて、設定ファイルを自由にカスタマイズしてください。

詳細は公式ドキュメントを参照：
- [ESLint Rules](https://eslint.org/docs/rules/)
- [Prettier Options](https://prettier.io/docs/en/options.html)
