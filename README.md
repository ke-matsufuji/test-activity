# test-activity

React Router 7を使用したフロントエンドアプリケーションの雛形です。

## セットアップ

```bash
npm install
```

## 開発サーバーの起動

```bash
npm run dev
```

ブラウザで `http://localhost:5173` を開いてください。

## ビルド

```bash
npm run build
```

ビルド結果は `build/` ディレクトリに出力されます。

## プロジェクト構成

- `app/root.tsx` - ルートコンポーネント
- `app/routes.ts` - ルート定義
- `app/routes/` - ページコンポーネント
- `app/app.css` - グローバルスタイル
- `vite.config.ts` - Vite設定
- `react-router.config.ts` - React Router設定（SPAモード）
