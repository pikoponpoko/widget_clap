# Chromeの「危険なサイト」誤判定を報告する手順

対象: https://hakushu.kazukisekiguchi.com

## 1. 現在の判定を確認する
1. https://transparencyreport.google.com/safe-browsing/search?url=hakushu.kazukisekiguchi.com を開く
2. 「安全でないコンテンツは検出されていません」と出れば、報告は不要（Chromeの警告は数時間〜1日で消える）

## 2. 誤判定を報告する（警告が出ている場合）
1. https://safebrowsing.google.com/safebrowsing/report_error/?hl=ja を開く
2. 「URL」に警告が出たアドレスをそのまま貼る（警告画面のアドレスバーからコピー）
3. 「詳細」に次を貼る
   `自分専用の管理画面です。Cloudflare Accessでログインした後のURLが誤ってフィッシングと判定されました。`
4. 「私はロボットではありません」にチェックして送信

## 3. 確実にしたい場合（Search Console）
1. https://search.google.com/search-console を開き、「プロパティを追加」→「ドメイン」に `kazukisekiguchi.com` を入力
2. 表示されたTXTレコードを Cloudflare の DNS（kazukisekiguchi.com → DNS → レコードを追加 → タイプ TXT、名前 `@`）に貼って保存
3. Search Console に戻って「確認」
4. 左メニュー「セキュリティと手動による対策」→「セキュリティの問題」を開く
5. 問題が表示されていれば「審査をリクエスト」を押し、手順2の文を貼って送信

審査は通常1〜3日。結果は Search Console に届く。
