# Hakushu 引き継ぎ資料

2026-12-17 作成。Claude（Claude Code のプロジェクト）から Google Antigravity へ開発を移すための資料です。作業を始める前にこのファイルと [AGENTS.md](AGENTS.md) を読んでください。ここに書いた内容と `docs/` の古い記述が食い違う場合は、このファイルとコードを優先します。

## 1. 概要

- **Hakushu** は、自分のWebサイトの任意のページに小さな画像ボタンを置き、訪問者に押してもらう（拍手）ウィジェットです。拍手後にお礼イラストを表示し、任意で感想を送ってもらえます。届いた感想は管理画面で読み、ダウンロード・印刷できます。
- 利用者は Owner（かずき）1人だけです。**他人向けの運営型サービス（SaaS）は作りません**（2026-10-30 決定。収益性が低く、他人のデータに責任を持ちたくないため）。
- 旧サービス「Web拍手」（clap.webclap.com）を18年使っていた本人が、その置き換えとして作りました。名称は「Hakushu」です。UIや文書で「Web拍手」という名称は使いません（旧サービスからの取り込み機能の説明は例外）。
- リポジトリ: `pikoponpoko/widget_clap`（既定ブランチ `main`）。
- 最終更新は PR #78（2026-11-24 マージ）。2026-12-17 時点で未マージのPRはありません。

## 2. 構成

| 項目 | 値 |
|---|---|
| 本番URL（Owner版） | https://hakushu.kazukisekiguchi.com （管理画面は `/admin`） |
| 本番Worker | `creator-support-widget`（設定 `wrangler.owner.jsonc`、エントリ `server/index.ts`、静的ファイル `dist-owner`） |
| 公開体験版Worker | `widget-clap`（設定 `wrangler.jsonc`、エントリ `server/preview.ts`、静的ファイル `dist`）。https://widget-clap.pikoponpoko.workers.dev/demo 。DBなし、ブラウザの localStorage にだけ保存 |
| D1 | `hakushu`（バインディング `DB`、IDは `wrangler.owner.jsonc` に記載） |
| R2 | `hakushu-images`（`IMAGES`、ボタン・お礼画像）、`hakushu-backups`（`BACKUPS`、バックアップと障害時の一時保存）。どちらも直接公開はオフ |
| Cron | `0 18 * * *`（毎日3:00 JST、バックアップ）と `5 0 * * *`。どちらも先に R2 に退避された拍手などを D1 へ移す |
| 認証 | Cloudflare Access（Self-hosted アプリ `hakushu`、パス `admin` と `api/owner` のみ保護、ポリシー `Owner only`）。Worker側でもJWTを検証（`server/security.ts`） |
| スパム対策 | Turnstile（感想フォーム、`appearance: "interaction-only"`）。サイトキーは `wrangler.owner.jsonc` の vars |
| 技術 | React 19 + TypeScript + Vite 7（フロント）、Hono 4（Worker）、zod、pdf-lib（PDF）、Playwright / Vitest（テスト）、Node 22.12 以上 |

### Secrets（値はリポジトリに書かない）

本番Workerに次の5つを `wrangler secret put` で登録済みです。値はCloudflareにだけあります。

- `ACCESS_TEAM_DOMAIN`、`ACCESS_AUDIENCE`、`OWNER_EMAIL`、`SPAM_SECRET`、`TURNSTILE_SECRET_KEY`

`LOCAL_OWNER_ENABLED` はローカル専用です。本番に設定しないでください。

### デプロイ

- 本番は Cloudflare **Workers Builds** が `main` への push で自動デプロイします。
  - Build command: `npm run build:owner`
  - Deploy command: `npx wrangler d1 migrations apply hakushu --remote --config wrangler.owner.jsonc && npx wrangler deploy --config wrangler.owner.jsonc`
  - 本番Workerのプレビュービルドはオフ（本番のD1/R2に接続してしまうため）。
- つまり **main にマージした時点で本番公開され、マイグレーションも本番D1に適用されます**。
- 体験版 `widget-clap` もGitHub連携でデプロイされ、PRごとにプレビューURL `https://<ブランチ名の/を-に置換>-widget-clap.pikoponpoko.workers.dev` が付きます（`wrangler.jsonc` の `"previews": {}` が必要）。これは体験版（DBなし）のプレビューで、Owner版の管理画面は確認できません。
- 「`wrangler.jsonc` の name を `creator-support-widget` にする」というCloudflareの自動提案・自動PRは採用しません。
- GitHub Actions は使いません（本人方針）。テストはローカルで実行し、通ったらマージします。

## 3. ディレクトリ

```
server/index.ts     Owner版Worker（全API、埋め込みページ、cron）
server/security.ts  Owner認証（Access JWT）、Origin検査、訪問者ID、入力検証
server/backup.ts    バックアップ作成・復元
server/fallback.ts  D1が使えないときのR2退避と復帰
server/preview.ts   公開体験版Worker
src/App.tsx         管理画面（ダッシュボード・届いた感想・ウィジェット・感想を印刷・データ管理）
src/Widget.tsx      お礼画面・感想フォーム（iframe内）
src/ClapButton.tsx  拍手ボタン（iframe内）
public/embed.js     設置先サイトに貼るスクリプト
src/styles.css      全スタイル（:root に色変数）
migrations/         D1マイグレーション
tests/              Vitest（*.unit.test.ts）とPlaywright（*.e2e.spec.ts）
docs/               仕様・運用メモ（一部古い。下記「既知の古い記述」参照）
```

管理画面のメニューは「ダッシュボード」「届いた感想」「ウィジェット」「感想を印刷」「データ管理」です。管理画面はPWA（`/app.webmanifest`、`/app-sw.js` は fetch に介入しない）で、インストールするとURLバーなしで開きます。PWA関連ファイル名を `admin` で始めないのは、Accessの保護対象に入れないためです。

## 4. 埋め込みの仕組み

設置先のページに次の1行を貼ります。**全ページで同じコードを使い回し**、押されたページのURLとタイトルを自動で記録します。ページごとに管理画面で設置先を作る方式にはしません。

```html
<script src="https://hakushu.kazukisekiguchi.com/embed.js" data-project="<スラッグ>" defer></script>
```

- 本人のサイト（kazukisekiguchi.com、Astro製、別リポジトリ `pikoponpoko/kazukisekiguchi.com`）のプロジェクトのスラッグは `kazuki`。Astroでは `<script is:inline ...>` が必要です。
- `data-tip="on"` を付けたページだけ、お礼画面の下に投げ銭リンクを出します。文言は `data-tip-label`（既定「任意の支援をする」、30文字まで）。
- ボタンとお礼画面は Shadow DOM と iframe（`/button/:slug`、`/widget/:slug`）で隔離。`frame-ancestors *` でどのサイトにも埋め込めます。「埋め込みを許可するサイト」設定は廃止済みで、代わりに「ブロックするサイト」（`projects.blocked_sites`、サブドメインを含む）があります。
- ボタン画像はOwnerが管理画面でアップロードした画像です。ファイル名が `@2x` / `@3x` で終わる画像はその倍率で縮小表示します（現行は `push-me@3x.webp`、480×412のアニメーションWebP、表示160×137）。ボタンにホバー演出は付けません。
- 押されたページのURLは http(s) のみ記録します。存在しないスラッグは空ページを返します。
- Owner版の `/`、`/demo`、`/about` は `/admin` へリダイレクトします（デモは体験版専用）。

## 5. 主要な仕組みとデータ

### 拍手・感想・リアクション
- 拍手: `POST /api/public/projects/:slug/claps`。同じ時間・同じページの連打は1件しか保存されません。1日の上限は `rate_limits` の日別カウンターで3,000件。
- 感想: `POST /api/public/projects/:slug/messages`。2,000文字まで。お名前（任意）、返事不要／返事が欲しい（`reply_wanted`）。「公開を許可」チェックは PR #76 で削除済み（DB列は残る）。NGキーワード（`projects.ng_words`）あり。
- リアクション: `POST /api/public/projects/:slug/reactions`。候補14種（❤🔥💯👏✨😭😂🙏😍🥰🤩😮👍🎉、`src/reactions.ts`）から1サイト最大8個。お礼画面の「もう一度」の下に1行で表示。
- お礼画面: イラストが最上部（見出しなし。「送信しました」見出しは PR #78 で削除）。お礼の一言（`thanks_message`）、表示順（`thanks_order`: random/sequential/fixed）、イラストはドラッグで並べ替え（`assets.sort_order`）。感想だけのフォームには見出し「メッセージ」が残っています。見出しフォントは Zen Kaku Gothic New 700（`public/fonts/zen-kaku-gothic-new/` に必要な分だけ同梱。CSP が `font-src 'self'` のため）。お気に入り機能は削除済み（`favorite_enabled` 列は互換のため残す）。

### 自分の拍手・感想の除外
- 管理画面を開いたブラウザには `hakushu_owner` Cookie が付き、そのブラウザからの拍手・感想・リアクションは記録しません。
- ブラウザ単位なので、スマホなどは各ブラウザで一度管理画面を開く必要があります。kazukisekiguchi.com 以外のドメインに埋め込むと、Safari/Firefox ではサードパーティCookieとして届かず除外されません。

### 拍手した人の属性・人数
- 拍手ごとに `claps.attrs`（JSON）に属性を記録: 地域（Cloudflareの country/region から都道府県＋市区町村。市区町村が地域名と同じなら空）、言語、端末/OS/ブラウザ（UA）、参照元ホスト、画面サイズ、初回/リピート。IPアドレスは保存しません。属性の記録は 2026-11-01 開始で、それ以前は対象外。
- 人数（`visitor`）は日付を含まないIPの鍵付きハッシュ。IPv6 は末尾64ビットが毎日変わるため /64 から作ります（IPv4 は従来どおり）。回線切替で人数が増え、同じWi-Fiは1人になる限界があります。
- リピート判定は、IP由来IDの一致、または iframe の localStorage `hakushu-bid` に入れた乱数ID（鍵付きハッシュを `claps.browser` に保存）の一致。2026-11-12 以前の拍手とはブラウザIDで結び付きません。

### ダッシュボード（`src/App.tsx`）
- 上部の数字カードは2枚（今日の「受け取った拍手」と感想）。右上の↗で、感想→感想一覧、拍手→タブカードの「拍手した人／拍手ごと」へ移動。届いた感想カードに最新の感想（PCは右に3行、スマホは下に2行、押すと全文モーダル）。累計は上に出しません。「未返信」カードは削除済み。
- 活動グラフ: タブは 時間別（初期）／日別／週別／月別／年別。時間別は0〜23時の全目盛り。拍手1回＝1ブロックの積み上げで、5/10/20回目で色が変わります。日付送り（‹ ›、日付はタップでネイティブピッカー）はタブと同じ行の右端。各棒の下にリアクションを多い順に縦並び（高さはサイトの有効リアクション数で固定）。拍手ブロックを押すとその拍手をした人の属性をポップアップ表示し、時間での絞り込みはしません（PR #77）。
- グラフの下に1枚のタブカード: ページ別の拍手（初期）／拍手した人（集計／拍手ごと）／リアクション／感想。タブを切り替えても見出し位置が動かず、カードはそれまでの最大の高さを保ちます。ページ名は新規タブで開くリンク、絞り込みは件数横の拍手アイコン（`clap-button.svg` と同じ手の線画、常に `--muted`、選択中は塗りつぶし）。
- 期間指定の入力欄は削除済み。日別・ページ別・リアクション・地域は直近30日（日別タブの‹›で30日送り）。
- 管理画面は前回の数字を localStorage（`hakushu-cache:`）に保存して即表示し、裏で更新します。アプリ復帰時の再読込は1分に1回まで。
- 機能のない表示（ワークスペースカード、Owner/永久無料、パンくず、非公開バッジ、フッターなど）は削除済み。上部バーはスマホのメニュー用のみ。円グラフは試作したうえで不採用（再提案しない）。

### 印刷・書き出し
- 「感想を印刷」（旧称「シール印刷」）: 感想をPDF化（日本語フォント Noto Sans JP を同梱）。
- 「統計を印刷」: 手帳サイズ（ジブン手帳・ほぼ日・システムダイアリー・システム手帳各リフィル）を選べます。寸法の根拠は [docs/planner-sizes.md](docs/planner-sizes.md)。
- CSV/JSON書き出し、画像込みの完全バックアップのダウンロード。

### 旧Web拍手からの取り込み（データ管理）
- 感想: 貼り付け／CSV／テキスト。`messages.source='import'`、統計から除外、返信不可。
- 拍手ログ: `imported_clap_days(project_id, day, claps, visitors)`。統計の日別・合計・累計に合算（ページ絞り込み・時間別は対象外）。
- 取得方法: 管理画面「web拍手から一括取得」でコピーするコンソール用スクリプト（`src/webclap-script.ts`）を旧サービスのページで実行し、保存したHTMLを取り込みます。
- 2026-11-06 に実ファイルで検証済み。感想197件（2009/02/03〜2026/10/14）を解析、本番取り込みは195件（URL入りの2件は自動スキップ）。拍手ログは6,484日分（2009/02/01〜2026/11/02）欠けなし、合計拍手7,187・人数5,564。

### バックアップ
- 毎日3:00 JSTに完全JSONを R2 `hakushu-backups` に保存。`daily/` を30日分、`monthly/` を12か月分保持。管理画面「データ管理 → クラウドのバックアップ」から世代ごとにダウンロード・復元できます。
- 外部クラウド（Googleドライブ／Dropbox）への自動保存は選択肢として提示しただけで未実装です。

### D1無料枠と障害時の動き
- D1無料枠は1日の読み取り500万行（UTC0時＝日本時間9時にリセット）。超えると課金はされず、その日はD1が止まります。
- 2026-11-02 に拍手ログ18年分の取り込みで超過しました（1日ごとの `count(*)` による二乗読み取りが原因、修正済み）。その後 PR #56 で読み取りを削減。
- D1が止まっている間は、ボタンは最新のR2バックアップから表示し、拍手・感想・リアクションは R2 に退避して cron で D1 に移します（PR #49〜51、`server/fallback.ts`）。
- **D1停止中は本番へのマイグレーション適用が失敗してデプロイが止まります。停止中にマイグレーションを含むPRをマージしないでください。** 新しいクエリは索引を使うか、`EXPLAIN QUERY PLAN` で全件走査にならないことを確認してください。

## 6. マイグレーション一覧

| ファイル | 内容 |
|---|---|
| 0001_initial | projects, claps, messages, replies, assets, rate_limits, audit_logs, backup_runs |
| 0002_widget_feature_flags | thanks_enabled, reply_enabled, tip_enabled |
| 0003_page_context | claps/messages に page_url, page_title |
| 0004_analytics_ng_words | claps.visitor、projects.ng_words |
| 0005_thanks_screen | thanks_order, thanks_message, sender_name, reply_wanted, assets.sort_order |
| 0006_blocked_sites | projects.blocked_sites |
| 0007_imported_messages | messages.source（'' / 'import'） |
| 0008_imported_clap_days | imported_clap_days |
| 0009_reactions | projects.reactions、reactions テーブル |
| 0010_clap_attributes | claps.attrs、visitor 索引 |
| 0011_date_indexes | claps/messages/reactions の created_at 索引 |
| 0012_assets_project_index | assets(project_id, sort_order, created_at, id) 索引 |
| 0013_clap_browser | claps.browser と部分索引 |

新しいマイグレーションは `0014_...sql` から連番で追加します。既存ファイルは書き換えません。`scripts/seed.sql` はローカル専用で、本番には使いません。

## 7. 主要API

詳細は [docs/api.md](docs/api.md)（一部古い）と `server/index.ts` を見てください。

公開API（認証なし）:
- `GET /api/public/projects/:slug`、`POST .../claps`、`POST .../reactions`、`POST .../messages`
- `POST /api/public/reply`（返信確認）、`GET /api/public/assets/:id`（画像）

Owner API（Access＋JWT検証、変更操作はOrigin一致必須）:
- 設定: `GET/POST /api/owner/projects`、`PUT /api/owner/projects/:id`、画像 `GET/POST /api/owner/projects/:id/assets`、`PUT .../assets/order`、`DELETE /api/owner/assets/:id`
- 感想: `GET /api/owner/messages`、`PATCH/DELETE /api/owner/messages/:id`、`POST /api/owner/messages/bulk`、`PUT .../reply`、`POST .../reply-token`
- 統計: `GET /api/owner/stats`、`/stats/periods`、`/stats/hours`（どちらも reactions を含む）、`/claps`、`/clap-attrs`、`/clap-block`、`POST /api/owner/claps/delete`
- 取り込み: `POST /api/owner/imports`、`POST /api/owner/imports/clap-days`
- バックアップ: `GET /api/owner/backup`、`/backup-status`、`/backups`、`/backups/:id`、`POST /api/owner/backups/:id/restore`、`/backup-now`、`/restore`
- 削除: `POST /api/owner/delete-messages`、`/purge`（確認文字列必須）
- `GET /api/owner/session`

集計はすべて日本時間です。

## 8. ローカル開発とテスト

Owner（本人）は Windows + PowerShell の初心者です。本人にコマンドを案内するときは、`npm` / `npx` ではなく `npm.cmd` / `npx.cmd` を使い、**1行ずつ**示してください（PowerShellの実行ポリシーで `.ps1` が止まることがあり、チャットからのコピーで改行が混ざりやすいため）。

```powershell
npm.cmd ci
npm.cmd run check
npm.cmd test
```

体験版をローカルで動かす:

```powershell
npm.cmd run dev
```

http://127.0.0.1:8787/demo を開きます。体験版のE2Eは別ターミナルで `npm.cmd run test:preview`。

Owner版をローカルで動かす（ローカルD1/R2を使い、本番には触れません）:

```powershell
Copy-Item .dev.vars.example .dev.vars
npm.cmd run db:local
npm.cmd run seed:local
npm.cmd run build:owner
npx.cmd wrangler dev --config wrangler.owner.jsonc --ip 127.0.0.1 --port 8787 --local-upstream 127.0.0.1:8787 --var TURNSTILE_SITE_KEY:
```

- `--local-upstream 127.0.0.1:8787` が必須です。`wrangler.owner.jsonc` の custom_domain ルートのホスト名が request.url に使われ、ローカルのOwner判定が通らないためです。
- `.dev.vars` では `TURNSTILE_SITE_KEY=` を空にします（上の `--var` でも可）。`.dev.vars` は使い終わったら削除してかまいません（`.gitignore` 済み）。
- 管理画面: http://127.0.0.1:8787/admin

Owner版E2E（上のサーバーを起動した状態で別ターミナル）:

```powershell
npm.cmd run test:e2e
```

- E2EはローカルDBを変更・復元します。実データのある環境では実行しないでください。
- 「works when pasted on another site」（他サイト埋め込み）テストは、ネットワーク制限のある環境では iframe が読めずタイムアウトすることがあります（Claudeのクラウド環境で発生。本人のPCでは未確認）。
- ブラウザを指定したい場合は `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` を設定します。
- 拍手ボタンのテストは本人のボタン画像（`public/buttons/push-me@3x.webp`）を使います。`tests/fixtures/push-me.gif` は旧画像のテスト用コピーです。

デプロイ設定の確認だけなら `npx.cmd wrangler deploy --dry-run --config wrangler.owner.jsonc`（アップロードしません）。

## 9. 作業ルール（本人の方針）

### 進め方
- 作業はブランチで行い、PRを作ります。**テストとビルドが通ったPRは、本人に確認せずマージしてよい**（2026-11-01 本人依頼）。結果は短く報告します。
- ただし main へのマージは本番公開を意味します。文言やデザインの細かい調整で、本人がプレビューを見てから公開したほうがよい場合は確認を求めます。本人の「OK」「y」はマージ・本番公開してよいという意味です。
- 取り消せない操作（本番の設定変更、本番データの削除・復元、決済、外部へのメッセージ送信）は事前に確認します。本人の許可なくメールやメッセージを送りません。
- 既存実装を活かし、全面的な作り直しや明示的な指示のない機能削除をしません。
- 更新のたびに、ブラウザで試せるプレビューのリンクを提示します。出せない場合は理由を伝えます（Owner版はプレビュービルドがないため、体験版プレビューかローカルの画面・スクリーンショットで示します）。
- 回答は日本語で。チャットが長くなったら区切りのよいところで新しいチャットに移ることを提案します。

### UI文言（[AGENTS.md](AGENTS.md) にも記載）
- UIには機能名・操作名・状態表示・必要な説明・エラーメッセージだけを置きます。キャッチコピー、サブタイトル、情緒的・詩的な文章、励ます文章は入れません。
- 読点を多用したキャッチコピー風の文言も禁止（例: 「もう一度、拍手」ではなく「もう一度」）。
- 文言を削除したら別の文章で埋めず、レイアウトを詰めます。
- サンプル・デモの例には実在のツール名（プリプロ名人、ストップウォッチなど）や自サイトのURLを使わず、「サンプルツール」「example.com」などの一般名を使います。
- **プレビューやスクリーンショットに架空の感想・コメント（感謝や応援のそれらしい文）を作って載せません**（2026-11-03 本人指摘）。中身のないダミー（「サンプル」など）か、空の状態で示します。
- 説明書・紹介文では一般的なIT用語をそのまま使います（「インストール」「アップデート」など。「入れる」「新しい版にする」と言い換えない）。

### デザイン
- 既存パレットの色だけを使います。くすんだ薄いベージュは使いません。
- グラフの棒だけは色分け（`:root` の `--clap-1`〜`--clap-4`: 水色・緑・オレンジ・赤）。それ以外は白・黒・グレー。
- 無断でドロップシャドウやぼかしを追加しません。
- UIは密度高くコンパクトに。無駄な余白・行間・大きすぎるボタンを作りません。アイコンにできる操作はアイコンにし、名前はツールチップに出します。最上部のツールバーは1行に収めます。
- 不要なセカンダリラベルや補足説明を置かず、レイアウトで伝えます。
- UIの文字は選択できないようにします。アプリはインストール可能（PWA）で、URLバーを出しません。
- PCとスマートフォン（320px幅まで）の両方で崩れないようにします。
- スクリーンショットは日本語が日本語の字形（Noto Sans JP など、実際にアプリで使うフォント）で表示される状態で撮ります。中国語の字形になっていたら撮り直します。

### 投げ銭
- Hakushu ではお金を扱いません。外部の投げ銭ページ（OFUSE、Ko-fi、Stripe支払いリンクなど）へのリンクを1つ置くだけです。お礼画面の下に控えめに表示し、ページごとにオン/オフ（`data-tip="on"`）。URL未設定なら表示しません。

### 不採用・やらないこと
- 運営型（SaaS）化。過去の設計案はありますが、2026-10-30 に見送りが決定しています。
- 旧Web拍手にあったメール転送・色テーマ切替・設定ウィザード。
- 円グラフ表示（PR #48 で試作し不採用）。
- お礼画面のお気に入り、感想の「公開を許可」。

## 10. 未完了・確認待ちの課題

1. **Googleセーフブラウジング誤判定の報告**: Chrome が Access のログイン完了URLをフィッシングと誤判定しました。報告手順は [docs/safe-browsing-report.md](docs/safe-browsing-report.md)。本人が報告したか、現在も警告が出るかは未確認です。
2. **手帳サイズの実測**: 統計印刷の手帳サイズの一部（ジブン手帳、ほぼ日など）は推定値です。本人の実測値を待っています（[docs/planner-sizes.md](docs/planner-sizes.md)）。
3. **外部クラウド連携**: Googleドライブ／Dropbox へのバックアップ自動保存は未実装（選択肢として提示しただけ）。
4. **Accessのセッション1か月化**: 管理画面で毎回ログインを求められる件で、Cloudflare ダッシュボードの `hakushu` アプリの Session Duration、`Owner only` ポリシーの Session duration、Settings → Authentication の Global session timeout を 1 month にする手順を案内済みです（コード変更なし）。設定結果は未確認です。1か月以内でも再ログインになる場合は端末（PC、インストール版、スマホ）を聞いて調べます。メールのワンタイムPINを使っている場合は Google ログインの追加を提案済みです。
5. **本番ボタン画像の差し替え確認**: `push-me@3x.webp` は本番の管理画面でアップロードし直す必要がありました（ファイル名のまま。Claudeアプリ経由では zip で渡した）。済んだかは本人に確認してください。
6. **実クラウドでの復旧演習**は未実施です（ローカルではE2Eで往復を検証済み）。手順は [docs/operations.md](docs/operations.md)。
7. **Safari/iOS・実プリンタでの印刷寸法**は未検証です。

## 11. 既知の古い記述

- [README.md](README.md) は体験版が既定だった頃の内容で、Owner版を「後続」「未接続」と書いています。Owner版は 2026-10-27 から本番稼働しています。また README の「Owner版では管理画面に登録したオリジンだけを許可」は廃止済みです（現在は `frame-ancestors *` とブロックリスト）。
- [docs/operations.md](docs/operations.md) 冒頭の「`wrangler.owner.jsonc` は未反映のテンプレート」「D1のIDはダミー」は古い記述です。
- [docs/api.md](docs/api.md) にはリアクション、取り込み、拍手属性、periods などのAPIが載っていません。
- `docs/spec-reconciliation.md`、`docs/creator_support_widget_plan_v2.md` は初期の計画書で、料金プラン・広告・お気に入り件数などは現在の方針（SaaSなし）と合いません。経緯の参考としてのみ使ってください。

## 12. リポジトリ外にある資料

- Claude のプロジェクトフォルダに、拍手ボタンの元データ `2019_190913_webclap.psd`（1204×1136、スマートオブジェクト5枚＝5フレーム、各0.1秒ループ）と、アプリアイコンの元画像 `hakushu/heart-icon/hakushu-heart-2048.png`（手描きハート、塗り `#a2eaba`）があります。リポジトリには入っていないので、必要なら本人がClaudeからダウンロードして保管してください。
- ボタン画像の作り方: PSDから透過のまま書き出し、余白をトリミングして480×412のロスレス・アニメーションWebP（`@3x`）にします。
- アプリアイコン: maskable はハート幅75%（Galaxyの角丸マスクで欠けないため）、ハートを幅の3%右・4%下に寄せています。iPhone/iPad用の起動画面は `public/icons/splash/`。既存のインストールはアンインストールして再インストールすると反映されます。
- Claude の Artifact（claude.ai 上）にWeb拍手との機能比較と本番接続手順の資料がありますが、内容の要点はこのファイルと `docs/operations.md` に反映済みです。

## 13. 変更履歴の要点（PR番号）

- #1 Hakushuに改名、1コード埋め込み / #2 時間別・ページ別解析、月別一括操作、NGキーワード / #3 本番リソース名 / #4 管理画面トップをダッシュボードに
- #6 お礼画面の改善（原寸表示、お礼の一言、表示順、お名前、返事の要否、並べ替え） / #7 デモ例を一般名に、Owner版の / を /admin へ / #8 他サイト埋め込みE2E
- #9〜#11 投げ銭リンク有効化、許可サイト廃止、ブロックするサイト / #14 ボタンのチラつき解消と高速化 / #15 Turnstile を必要時のみ表示 / #18 管理画面のPWA化
- #19 自分の拍手を除外、人数集計 / #20 手帳サイズ印刷 / #21 #24 旧Web拍手の感想・拍手ログ取り込み / #23 お礼画面のお気に入り削除とコンパクト化
- #27 R2バックアップの世代管理 / #29 #34 グラフのタブ化と棒の色分け / #32 投げ銭はページごとのオン/オフ / #33 #53 リアクション / #36 拍手者の属性
- #38 起動・復帰の高速化 / #40 自分の感想も除外 / #42 地域を市区町村まで / #44 機能のない表示を削除 / #47 期間指定の削除
- #49〜#51 D1停止中のR2退避 / #52 #54 #78 お礼画面の見出し（最終的に削除） / #55 ボタン画像を3倍解像度WebPに / #56 D1読み取り削減 / #57 #72〜#74 アプリアイコン
- #58 assets索引（0012） / #59 絞り込みを拍手アイコンに / #60〜#65 ダッシュボードのタブカード化 / #66 IPv6を/64で判定 / #67 余白とタブ行の整理 / #68 リアクションタブの日付表示
- #69 拍手ごとの属性一覧 / #70 ブラウザIDでリピート判定 / #71 拍手ブロックのポップアップ / #75 数字カードのリンクと最新の感想 / #76 公開許可チェックの削除 / #77 拍手ブロックで時間を絞り込まない
