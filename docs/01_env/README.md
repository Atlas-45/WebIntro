# 第1章: 環境構築

## 学習目標

この章では、Webフロントエンド開発に必要な環境を構築し、最初のHello Worldアプリケーションを作成します。

- VS Codeのインストールと設定
- Node.jsのインストールと動作確認
- GitHubアカウントの作成とGitの設定
- Next.jsプロジェクトの作成と起動

---

## 1. VS Codeのインストール

### 1-1. ダウンロードとインストール

Visual Studio Code（VS Code）は、無料で使える高機能なコードエディタです。

1. [VS Code公式サイト](https://code.visualstudio.com/)にアクセス
2. お使いのOS（Windows / macOS / Linux）に対応したインストーラーをダウンロード
3. インストーラーを実行し、指示に従ってインストール

> **📸 スクリーンショット**: VS Code公式サイトのダウンロードページ

### 1-2. 推奨拡張機能のインストール

VS Codeを起動したら、以下の拡張機能をインストールしましょう：

1. **ESLint** - JavaScriptの構文チェック
2. **Prettier - Code formatter** - コードの自動整形
3. **ES7+ React/Redux/React-Native snippets** - Reactのコードスニペット
4. **Auto Rename Tag** - HTMLタグの自動リネーム

> **📸 スクリーンショット**: 拡張機能のインストール画面

**インストール手順**:
1. VS Codeの左サイドバーから「拡張機能」アイコンをクリック
2. 検索バーに拡張機能名を入力
3. 「インストール」ボタンをクリック

---

## 2. Node.jsのインストール

Node.jsは、JavaScriptをブラウザ外で実行するための環境です。Next.jsの開発に必須です。

### 2-1. インストール方法

**推奨**: LTS（Long Term Support）版をインストールしてください。

#### Windowsの場合

1. [Node.js公式サイト](https://nodejs.org/)にアクセス
2. 「LTS（推奨版）」をダウンロード
3. インストーラーを実行し、指示に従ってインストール

#### macOSの場合

**方法1**: 公式サイトからインストール
- 上記Windowsと同様の手順

**方法2**: Homebrewを使う（推奨）
```bash
brew install node
```

#### Linuxの場合

```bash
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Fedora
sudo dnf install nodejs
```

### 2-2. インストール確認

ターミナル（またはコマンドプロンプト）を開いて、以下のコマンドを実行します：

```bash
node -v
npm -v
```

バージョン番号が表示されればインストール成功です。

> **📸 スクリーンショット**: ターミナルでのバージョン確認

**期待される出力例**:
```
v20.11.0
10.2.4
```

---

## 3. Gitの設定とGitHub

### 3-1. Gitのインストール

#### Windowsの場合

1. [Git for Windows](https://gitforwindows.org/)からダウンロード
2. インストーラーを実行（基本的にデフォルト設定でOK）

#### macOSの場合

```bash
# Homebrewを使用
brew install git

# またはXcode Command Line Toolsをインストール
xcode-select --install
```

#### Linuxの場合

```bash
# Ubuntu/Debian
sudo apt-get install git

# Fedora
sudo dnf install git
```

### 3-2. Git初期設定

ターミナルで以下のコマンドを実行します：

```bash
git config --global user.name "あなたの名前"
git config --global user.email "your.email@example.com"
```

確認：
```bash
git config --list
```

### 3-3. GitHubアカウントの作成

1. [GitHub](https://github.com/)にアクセス
2. 「Sign up」から新規アカウントを作成
3. メールアドレスを認証

> **📸 スクリーンショット**: GitHub登録画面

---

## 4. Next.jsプロジェクトの作成

いよいよ、最初のNext.jsプロジェクトを作成します！

### 4-1. プロジェクトの作成

ターミナルで以下のコマンドを実行します：

```bash
npx create-next-app@latest my-first-app
```

以下のような質問が表示されます。推奨設定：

```
✔ Would you like to use TypeScript? … Yes
✔ Would you like to use ESLint? … Yes
✔ Would you like to use Tailwind CSS? … Yes
✔ Would you like to use `src/` directory? … Yes
✔ Would you like to use App Router? … Yes
✔ Would you like to customize the default import alias? … No
```

> **📸 スクリーンショット**: create-next-appの実行画面

### 4-2. プロジェクトディレクトリに移動

```bash
cd my-first-app
```

### 4-3. 開発サーバーの起動

```bash
npm run dev
```

ブラウザで `http://localhost:3000` にアクセスすると、Next.jsのウェルカムページが表示されます。

> **📸 スクリーンショット**: Next.jsのウェルカムページ

---

## 5. Hello Worldを作ってみよう

### 5-1. ファイルの編集

VS Codeでプロジェクトを開きます：

```bash
code .
```

`src/app/page.tsx` を開いて、以下のように書き換えます：

```tsx
export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <h1 className="text-4xl font-bold">Hello World!</h1>
      <p className="mt-4 text-xl">私の最初のNext.jsアプリです</p>
    </main>
  )
}
```

保存すると、ブラウザが自動的にリロードされ、「Hello World!」が表示されます。

> **📸 スクリーンショット**: Hello World表示画面

---

## ミニ課題

### 課題1: 自己紹介ページを作ろう

`page.tsx`を編集して、以下の情報を含む自己紹介ページを作成してください：

- あなたの名前
- 趣味や興味のあること
- このコースで学びたいこと

**ヒント**: `<h1>`, `<h2>`, `<p>` タグを使って構造化しましょう。

<details>
<summary>解答例</summary>

```tsx
export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <h1 className="text-4xl font-bold mb-8">自己紹介</h1>

      <div className="max-w-2xl">
        <h2 className="text-2xl font-semibold mb-4">名前</h2>
        <p className="mb-6">山田太郎です</p>

        <h2 className="text-2xl font-semibold mb-4">趣味</h2>
        <p className="mb-6">
          プログラミングと読書が好きです。
          最近はWeb開発に興味があります。
        </p>

        <h2 className="text-2xl font-semibold mb-4">学びたいこと</h2>
        <p>
          ReactとNext.jsを使って、
          自分のポートフォリオサイトを作りたいです。
        </p>
      </div>
    </main>
  )
}
```

</details>

---

## よくあるエラーと解決策

### エラー1: `command not found: node`

**原因**: Node.jsがインストールされていない、またはPATHが通っていない

**解決策**:
1. Node.jsを再インストール
2. ターミナルを再起動
3. `echo $PATH` でPATHを確認

### エラー2: `npm ERR! EACCES: permission denied`

**原因**: npmのグローバルインストール時の権限エラー

**解決策（macOS/Linux）**:
```bash
sudo chown -R $(whoami) ~/.npm
```

### エラー3: `Port 3000 is already in use`

**原因**: ポート3000が既に使用されている

**解決策**:
1. 既存のプロセスを終了する
2. または別のポートを使用: `npm run dev -- -p 3001`

### エラー4: TypeScriptの型エラー

**原因**: 型定義が不一致

**解決策**:
```bash
# 型定義パッケージを再インストール
npm install --save-dev @types/react @types/node
```

### エラー5: `Cannot find module 'next'`

**原因**: 依存関係がインストールされていない

**解決策**:
```bash
npm install
```

---

## まとめ

この章では以下のことを学びました：

- ✅ VS Codeのインストールと設定
- ✅ Node.jsとnpmのインストール
- ✅ Gitの設定とGitHubアカウント作成
- ✅ Next.jsプロジェクトの作成
- ✅ 開発サーバーの起動とHello World

次の章では、HTML & CSSについて学びます。

---

## 参考リンク

- [VS Code公式ドキュメント](https://code.visualstudio.com/docs)
- [Node.js公式サイト](https://nodejs.org/)
- [Next.js公式ドキュメント](https://nextjs.org/docs)
- [GitHub Docs](https://docs.github.com/)
