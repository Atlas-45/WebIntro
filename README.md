# 書けるフロントエンド完全攻略

HTML / CSS / JavaScript / TypeScript / React / Next.js を使った**Webページ・UIを自分で書ける技術**を、基礎から応用まで体系的に学べる教材リポジトリです。

初学者でも迷わず、最終的に**自力でWebサイトを構築・公開できる状態**を目指します。
必ずこのページの最後の重要を読んでください。

---

## 🎯 このコースで学べること

| 学習ゴール | 内容 |
|-----------|------|
| 技術力 | TypeScript / React / Next.js を理解し使い分けできる |
| 実装力 | UIコンポーネントを組み立ててWebサイトを書ける |
| 設計力 | 情報設計・状態管理を踏まえて書ける |
| 発信力 | GitHub Pages または Vercel で公開できる |
| 自走力 | 自力で環境構築からデプロイまで実行できる |

---

## 📚 カリキュラム

| 章 | 内容 | 成果物 |
|----|------|--------|
| [第1章: 環境構築](./docs/01_env/) | VS Code / Node.js / GitHub / Next.js 初期化 | Hello World |
| [第2章: HTML & CSS](./docs/02_html-css/) | レイアウト・レスポンシブ・基本スタイル | 個人プロフィールページ |
| [第3章: JavaScript基礎](./docs/03_js/) | DOM操作、イベント制御 | インタラクティブUI |
| [第4章: TypeScript入門](./docs/04_ts/) | 型安全なコンポーネント設計 | 型安全ToDoアプリ |
| [第5章: React基礎](./docs/05_react/) | コンポーネント化、状態管理 | 高機能ToDoアプリ |
| [第6章: Next.js入門](./docs/06_nextjs/) | ルーティング、画像最適化 | 複数ページサイト |
| [第7章: UX向上](./docs/07_ux/) | フォーム、API通信、SPA強化 | 簡易Webサービス |
| [第8章: 公開と運用](./docs/08_deploy/) | Vercel デプロイ、メタ情報設計 | 公開作品URL |
| [第9章: 応用・総合制作](./docs/09_final/) | 自由制作、改善サイクル | 個人Webサイト完成 |

---

## 🚀 はじめ方

### 前提条件

- パソコン（Windows / macOS / Linux）
- インターネット接続
- やる気と好奇心！

### ステップ1: このリポジトリをクローン

```bash
git clone https://github.com/K-Subaru-nd80/WebIntro.git
cd WebIntro
```

### ステップ2: 第1章から順番に学習

```bash
# 第1章の教材を読む
cat docs/01_env/README.md

# サンプルコードを確認
cat samples/01_env/README.md
```

### ステップ3: 実際に手を動かす

各章のサンプルコードを自分で実装してみましょう。

```bash
# 例: 第1章のサンプルを作成
npx create-next-app@latest my-first-app
cd my-first-app
npm run dev
```

---

## 📂 ディレクトリ構成

```
WebIntro/
├── docs/                   # 教材（Markdown形式）
│   ├── 01_env/            # 第1章: 環境構築
│   ├── 02_html-css/       # 第2章: HTML & CSS
│   ├── 03_js/             # 第3章: JavaScript基礎
│   ├── 04_ts/             # 第4章: TypeScript入門
│   ├── 05_react/          # 第5章: React基礎
│   ├── 06_nextjs/         # 第6章: Next.js入門
│   ├── 07_ux/             # 第7章: UX向上
│   ├── 08_deploy/         # 第8章: 公開と運用
│   └── 09_final/          # 第9章: 応用・総合制作
├── samples/                # 動くサンプルコード
│   ├── 01_env/
│   ├── 02_html-css/
│   ├── ...
│   └── 09_final/
├── CHANGELOG.md            # 変更履歴
└── README.md               # このファイル
```

---

## 💡 学習のコツ

### 1. 順番に進める

章は基礎から応用へと段階的に構成されています。飛ばさずに順番に学習することをおすすめします。

### 2. 手を動かす

読むだけでなく、必ず自分でコードを書いて実行してみましょう。

### 3. エラーを恐れない

エラーは成長のチャンス。各章の「よくあるエラーと解決策」を参考に、自力で解決してみましょう。

### 4. ミニ課題に挑戦

各章末のミニ課題に挑戦することで、理解が深まります。

### 5. 成果物を公開する

学んだことを形にして、Webに公開してみましょう。第8章でデプロイ方法を学びます。

---

## 🎓 対象読者

- Webフロントエンド初心者〜中級者
- UI/UX・Web制作に興味がある学習者
- 自分のWebサイトを作りたい人
- プログラミングの基礎を学びたい人

---

## 🛠 技術スタック

このコースで扱う技術：

- **HTML5** - Webページの構造
- **CSS3** - スタイリング
- **JavaScript (ES6+)** - プログラミング
- **TypeScript** - 型安全な開発
- **React** - UIライブラリ
- **Next.js** - Reactフレームワーク
- **Tailwind CSS** - ユーティリティファーストCSS
- **Git & GitHub** - バージョン管理
- **Vercel** - デプロイ・ホスティング

---

## 📖 推奨学習時間

- **第1章**: 2時間
- **第2章**: 4時間
- **第3章**: 6時間
- **第4章**: 4時間
- **第5章**: 6時間
- **第6章**: 4時間
- **第7章**: 6時間
- **第8章**: 3時間
- **第9章**: 10時間以上（総合制作）

**合計**: 約45時間（自分のペースで進めましょう）

---

## 🤝 フィードバック・質問

### バグ報告・改善提案

GitHub Issuesで受け付けています：
[Issues](https://github.com/K-Subaru-nd80/WebIntro/issues)

### プルリクエスト

誤字脱字の修正や内容の改善は、プルリクエストをお送りください。

---

## 📜 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

---

## 🌟 コントリビューター

このプロジェクトに貢献してくださった皆様に感謝します。

---

## 📌 参考リンク

### 公式ドキュメント

- [MDN Web Docs](https://developer.mozilla.org/) - HTML/CSS/JavaScript
- [TypeScript公式](https://www.typescriptlang.org/docs/)
- [React公式](https://react.dev/)
- [Next.js公式](https://nextjs.org/docs)
- [Tailwind CSS公式](https://tailwindcss.com/docs)

### コミュニティ

- [Stack Overflow](https://stackoverflow.com/)
- [Qiita](https://qiita.com/)
- [Zenn](https://zenn.dev/)
- [Next.js Discord](https://discord.com/invite/bUG2bvbtHy)

### 学習リソース

- [freeCodeCamp](https://www.freecodecamp.org/)
- [JavaScript.info](https://ja.javascript.info/)
- [Web.dev](https://web.dev/)

---

## 🎉 完走したら

すべての章を完了したら、以下を試してみましょう：

1. **ポートフォリオサイトを作成**
   - これまで学んだことを活かして、自分のポートフォリオサイトを作りましょう

2. **GitHubで公開**
   - 作成したプロジェクトをGitHubで公開して、他の人に見てもらいましょう

3. **SNSでシェア**
   - 学習の成果をTwitter/Xなどでシェアしましょう
   - ハッシュタグ: `#WebIntro` `#フロントエンド学習`

4. **次のステップへ**
   - さらに学びたい方は、第9章の「次のステップ」を参照してください

---

## 💬 最後に

Webフロントエンド開発は、学び始めは大変かもしれませんが、一歩ずつ進めば必ず形になります。

このコースがあなたのWeb開発の旅の良きパートナーとなることを願っています。

# 重要
このコンテンツの内容は全てClaudeが作成したものであり、このコードを実行して何らかの被害に遭われても、一切の責任を負いません。

**Let's build the web together! 🚀**

---

**作成者**: [K-Subaru-nd80](https://github.com/K-Subaru-nd80)
**最終更新**: 2025年11月17日
