# x0y14.dev

ポートフォリオとブログを兼ねた個人サイト。[EmDash](https://github.com/emdash-cms/emdash)（Astro ベースの CMS）の Cloudflare 用ブログテンプレートを元に、作品用の `projects` コレクションを追加している。

- ランタイム: Cloudflare Workers（worker 名 `me`）
- DB: D1（`x0y14-dev`）
- メディア: R2（`x0y14-dev-media`）
- 管理画面: `/_emdash/admin`

## コンテンツの種類

| コレクション | 用途 | URL |
|---|---|---|
| `projects` | 作品・ポートフォリオ | `/work`, `/work/:slug` |
| `posts` | ブログ記事 | `/posts`, `/posts/:slug` |
| `pages` | 固定ページ（About など） | `/pages/:slug` |

スキーマと初期データは `seed/seed.json` にある。DB が空の状態で初回セットアップしたときに適用される。`projects` の `featured` をオンにした作品はトップページに出る。

## ローカル開発

```bash
pnpm install
pnpm dev
```

http://localhost:4321/_emdash/admin を開いてセットアップウィザードを完了する（パスキー登録が必要）。開発中にパスキーを省略したい場合は `/_emdash/api/setup/dev-bypass?redirect=/_emdash/admin` を開く。

## デプロイ

```bash
pnpm wrangler login
pnpm run deploy
```

初回デプロイ時に `wrangler.jsonc` に書いた名前で D1 データベースと R2 バケットが作られる。デプロイ後、本番の `/_emdash/admin` で最初にセットアップを終えた人が管理者になるので、デプロイしたらすぐにセットアップすること。

サンドボックス付きプラグインを使う場合は Workers Paid プランにして `wrangler.jsonc` の `worker_loaders` を有効にする。
