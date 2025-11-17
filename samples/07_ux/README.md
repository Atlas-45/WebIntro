# 第7章: UX向上 - サンプルコード

天気アプリのサンプルです。

## セットアップ

```bash
npx create-next-app@latest weather-app
cd weather-app
npm run dev
```

## 主要機能

- 都市名検索
- 天気情報の表示
- ローディング状態
- エラーハンドリング
- フォームバリデーション

## API設定

OpenWeatherMap APIを使用します：

1. [OpenWeatherMap](https://openweathermap.org/api)でアカウント作成
2. APIキーを取得
3. `.env.local` に設定

```bash
NEXT_PUBLIC_WEATHER_API_KEY=your_api_key_here
```

## 学習ポイント

1. フォームのバリデーション
2. 非同期処理とローディング状態
3. エラーハンドリング
4. カスタムフック `useApi`
5. ユーザー体験の向上
