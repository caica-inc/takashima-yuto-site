# 高嶌悠人：更新・公開ガイド

確認日：2026-09-10。サイトの編集箇所と公開先をまとめた運用ガイドです。

## 管理先

- GitHub：https://github.com/caica-inc/takashima-yuto-site
- 本番の基準ブランチ：`main`（変更前にVercelのProduction Branch設定と照合）
- 構成：静的HTML
- Vercel：チーム `caica-6eca556c` / プロジェクト `takashima-yuto`（[確認できたデプロイ](https://vercel.com/caica-6eca556c/takashima-yuto/9EQJk5wyVxkYhA2k7JyX4s8SdXKy)）

Vercel再接続後、チーム・プロジェクト・割り当てドメインをAPIで直接確認しました（下記参照）。Root Directory、Build Command、Output Directory、Production Branch、環境変数は今回の取得結果に含まれず、設定値は未確認です。

## 編集する場所

| 変更したい内容 | ファイル・フォルダ |
| --- | --- |
| 文章・レイアウト・動き | `index.html` |
| アイコン | `favicon.svg` |

画像・PDFなどを追加するときの配置先：`images/（新規画像追加時の標準位置）`。追加したファイルを実際にページから参照してください。フォルダを作っただけでは表示は変わりません。

## 共通の更新手順

1. このガイドと案件固有の指示を確認し、変更するページと内容を決める。
2. `main` の最新状態から `update/内容-日付` の作業ブランチを作る。
3. 上の正本ファイルを編集し、変更をコミットしてPull Requestを作る。
4. VercelのPreviewで文章・リンク・画像・スマートフォン表示を確認する。フォームやログインに変更がある場合は、その動作も確認する。
5. 確認できた変更を `main` にマージする。VercelのProduction Branchがmainに設定されていれば、本番へ自動反映される。
6. Vercelの完了表示と公開ページを確認する。

AIへの依頼例：

> このリポジトリの SITE_MANAGEMENT.md を読み、指定したページの「変更前」を「変更後」に修正してください。関連ページも確認し、変更内容と確認結果を知らせてください。

## Vercel設定の基準

| 項目 | このサイトの基準 |
| --- | --- |
| Git Repository | `caica-inc/takashima-yuto-site` |
| Root Directory | リポジトリ直下（`.`） |
| Framework Preset | Other |
| Build Command | 指定なし（Overrideを無効にする） |
| Output Directory | ルート（ビルドなし） |
| Production Branch | `main` |

Vercel設定を変更する前に現状と照合します。構成が異なるサイトへ同じBuild CommandやOutput Directoryを一律適用しないでください。

## このサイト固有の注意点

- index (1).html は本番の正本として扱わず、現行の index.html を編集する。既存の副本は役割確認前に削除しない。
- GitHub名とVercel名（takashima-yuto）が異なる。既存リンクを維持し、管理表で対応を明記する。

## ファイルの入れ方

- サイト一式を別の親フォルダで包んで追加せず、既存リポジトリ内の同じパスへ反映する。
- `index-final.html` や日付違いのZIPを増やす代わりに、Gitの履歴とブランチで版を管理する。
- APIキー・パスワード・顧客データのバックアップを公開用ファイルへ入れない。秘密情報はVercelの環境変数等、用途に合った管理先を使う。
- 新しいVercelプロジェクトを更新のたびに作らない。通常はこのリポジトリに接続した既存プロジェクトを使う。
- 不具合時は直前の変更をrevertし、必要に応じてVercelの以前の正常なデプロイへ戻す。データベース変更は別途確認する。

## 管理ガイド導入時の反映範囲

このガイド・READMEの入口・Pull Requestのひな形を追加しました。サイト本体のファイル配置、デザイン、Vercelの設定、ドメインは変更していません。

## カイカAに揃えた表示・構成（2026-09-10 更新。2026-12-18 に下の「立ち上げサポートの見た目と文体にそろえた」へ置き換え）

前回の約2.8秒の冒頭演出を廃止し、カイカのAパターンを基準に揃えました。2026-12-18 までは、以下を基準にしていました。

- 冒頭の名前は初めから黒く塗られた形を使う。輪郭描画・塗り替えは行わず、2.1秒かけて透明度と縮尺を整える。3.6秒から650msで名前を消し、4.35秒から800msで幕を上げる。本文は約5.15秒後に登場する。
- スクロール表示はAと同じ1.35秒、移動20px（740px以下は14px）、間隔140ms。初期表示の遅延は最大900ms、スクロール時は420ms。表示済みの情報は再度隠さない。
- 見出しはZen Kaku Gothic New、本文はNoto Sans JP、英字はInter。本文は16px・ウェイト500。主見出しは36〜76px、セクション見出しは30〜46pxとする。
- ヒーローは中央の大見出しと、その下の左揃えの説明で構成する。全体の最大幅・左右40px／モバイル24pxの余白、経歴などの読み幅をAに合わせる。
- PC・スマートフォンとも上部の固定追従ヘッダーと開閉式メニューを使う。セクション見出しは日本語→英語→説明の順序に統一する。
- 進め方はPCで4段階を横並び、1000px以下で2列、740px以下で1列とする。書籍一覧はAと同じ開閉式にし、すべてのシリーズ・年度版を保持する。印刷時は一覧を開く。
- アンカー直接アクセス・履歴復帰では冒頭を省略し、強制的にページ最上部へ戻さない。タップ・スクロール・キー操作でスキップできる。
- 動きの停止、OSのモーション低減、JavaScriptやIntersectionObserverが使えない場合も本文を読める状態にする。
- 既存の本文、経歴、書籍、費用の説明、フォームの送信先、アイコン、ドメイン設定は保持する。

参照したカイカAの実装：`public/a/adjustments.css`、`public/unified.css`、`scripts/build.mjs` のA用設定、`public/scroll-motion.js`。参照コミット：`ee9b94724137e0764361dcb3c4452886f700f928`。

検証：JavaScript構文、HTML構造・本文保持・リンク・画像参照を確認。実行コードでロゴと本文の表示順、スキップ、モーション低減、アンカー・履歴復帰、フォーカス、停止・再開、メニュー開閉、API欠落時のフォールバックを確認した。実ブラウザでの外観確認は未実施。

上記の表示調整時点ではVercelの直接接続が403でしたが、その後の再認証でアクセスは復旧しました。公開は既存のGitHub連携を利用します。

## Vercel再接続後の確認（2026-09-10）

チーム：`caica-6eca556c`。次のリンクを管理・公開確認の入口として使用します。

| プロジェクト | 管理画面 | 割り当てURL | 確認時の本番デプロイ |
| --- | --- | --- | --- |
| `takashima-yuto` | [開く](https://vercel.com/caica-6eca556c/takashima-yuto) | [www.takashima-yuto.com](https://www.takashima-yuto.com) / [takashima-yuto.vercel.app](https://takashima-yuto.vercel.app) / [takashima-yuto.com](https://takashima-yuto.com) | READY |

READYはデプロイ処理の成功を示す確認結果です。ページ表示・フォーム・認証の実動作を検証した結果ではありません。Vercelの設定変更は行っていません。

## 立ち上げサポート（/grow/）をつなぐ（2026-12-18）

- URL は takashima-yuto.com/grow/ です（2026-12-18、本人「launch ではなく、grow に」）。同じ日に一度 /launch/ で公開したので、/launch/ とその下は /grow/ の同じ場所へ移します（`vercel.json` の redirects、恒久的な移動）。caica.tokyo 側の URL は caica.tokyo/launch/ のままです。
- takashima-yuto.com/grow/ は、北海道で事業をはじめる方への立ち上げサポートのページです。ページの中身はこのリポジトリには置かず、`vercel.json` の rewrites で Vercel プロジェクト `caica-launch`（https://caica-launch.vercel.app/ ）を表示しています。caica.tokyo/launch/ と同じ本体で、本文の正本は caica-inc/caica-workspace のブランチ `claude/cool-euler-2mkvsx` の `docs/osusowake/lp-c/` です。
- caica.tokyo/grow/（もとは caica.tokyo/launch/）とまったく同じページを出しています。違うのはドメインと、場所の名前（/grow/）だけです（中身について、2026-12-18、本人「中身はそのままでいい。これでいい。ドメインを変えるだけ」）。名前も「カイカ 立ち上げサポート」のままです（名前はまだ相談中）。
- caica-workspace 側には、カイカのサイトの4案に合わせた A〜D の見た目と、カイカを外した個人名義の版も作ってありますが、公開していません。出すときの手順は caica-workspace 側の `docs/osusowake/17_個人サイトへの移設_引き継ぎ.md` にあります。
- 検索で正規とする URL（canonical）は takashima-yuto.com/grow/ です（2026-12-18、本人「データとして正で持たせたいのは個人なので、takashima-yuto.com の方」。それまでは caica.tokyo/launch/）。caica.tokyo/grow/ も同じページを出し、その canonical はこちらを指します。
- つなぎ方：caica.tokyo（caica-inc/caica-tokyo）の `vercel.json` と同じ形で、場所の名前だけ /grow/ にしています。/grow/ → caica-launch のトップ、/grow/ の下（画像・ロゴ・共有画像）→ caica-launch の同じ場所。ページの中の画像は相対パスなので、/grow/ の下でもそのまま出ます。`trailingSlash: true` で、/grow は /grow/ に移ります（拡張子のあるファイルは移りません）。
- 本文や見た目を直すときは、caica-workspace 側で直して caica-launch を出しなおします。このリポジトリを触る必要はありません。
- トップ（`index.html`）には、「カイカ 立ち上げサポート」の段（`#grow`、進め方と経歴のあいだ）、メニューの項目、フッターのリンクを足しました。

## 立ち上げサポートの見た目と文体にそろえた（2026-12-18 更新）

本人の依頼「https://takashima-yuto.com/launch/ このトーンで、https://takashima-yuto.com/ を作って」「文体もこれに合わせたい」で、トップ（`index.html`）を、立ち上げサポートのページ（デザインC、淡い緑 #c6d3be）の見た目と文体に作り直しました。今後の修正は、この形を基準にします。上の「カイカAに揃えた表示・構成」は使いません。

- 見た目：立ち上げサポートの CSS（caica-inc/caica-workspace のブランチ `claude/cool-euler-2mkvsx`、`docs/osusowake/lp-c/src/style.css`、コミット eefea49 時点）を `index.html` の中にそのまま入れ、このページ用の部品を末尾に足しています。立ち上げサポート側の CSS を直しても、こちらには自動では入りません。
- ヘッダー：左に takashima-yuto.com の文字ロゴだけを置きます（名前「高嶌悠人」は添えない。2026-12-18、本人の指示）。
- 字：英字は Cormorant Garamond の斜体、見出しと読みものは Shippori Mincho、本文は Zen Kaku Gothic New（Google Fonts）。`lang="ja"`。
- 色：地色はライラック #bdb4d8（地色の上の補足文字 #3a3548、ダークモードの地色 #2b2638）。法人（caica.tokyo、淡い緑 #c6d3be）と個人を色で分けるため（2026-12-18、本人の依頼）。値は立ち上げサポートの style.css の `:root[data-site=ty]` と同じで、このページは `<html data-site="ty">` でそれを使います。/grow/ も takashima-yuto.com で開いたときは同じライラックになります（caica.tokyo/grow/ は緑のまま）。ファビコン（favicon.svg・favicon.ico・apple-touch-icon.png）も、形はそのままで地色をライラックにしました（読み込みの印は ?v=sun-lilac-1）。
- 色の帯の順：ヒーロー（色）→ はじめまして（白）→ できること（緑）→ ご相談の例（白）→ 関わり方（白）→ 進め方（黒）→ カイカ 立ち上げサポート（緑）→ 経歴（白）→ 株式会社カイカ（緑）→ よくある質問（白）→ お問い合わせ（緑）→ フッター（黒）。
- 動き：冒頭の幕（名前を出してから幕を上げる演出）と、動きを止めるボタンはやめました。立ち上げサポートと同じく、ヒーローの円がゆっくり現れ、ブロックはスクロールで現れます。OS で動きを減らす設定にしている方には、動かさずに出します。
- 文体：caica-workspace の `docs/osusowake/00_文体メモ.md` に合わせて、本文を書き直しました。自分のことは「わたし」、ですます調で、決めごとは「一緒に決めましょう」のように歩み寄る書き方にしています。「支援」など、メモで使わないとした言葉は使っていません。見出しとリード文は、文節のキリで2行に改行しています。
- 事実はそのままです：経歴、学歴・職歴・競技歴、書籍の一覧、関わり方の目安（回数・時間）、費用と契約の条件（月単位・翌月から終えられる・違約金なし・秘密保持契約）、返信の目安（1〜2営業日）は変えていません。
- 英語の一行「It starts with listening.」は、立ち上げサポートの「Half a step outside capitalism.」に合わせて新しく足したものです。日本語の一行は「聞くことから、始める。」から「聞くことから、はじめています。」にしました。
- お問い合わせ：送り先（Formspree `xoeqawry`）、件名「takashima-yuto.com からのお問い合わせ」、項目（種類・氏名・会社名・役職・メール・内容）、迷惑送信よけの `_gotcha` は前と同じです。
- 画像：経歴の写真は `portrait.jpg`（前から置いてあったもの）、株式会社カイカのロゴは `images/caica_logo_k.svg`（立ち上げサポートと同じロゴ）。CAICA の文字を組まずに、画像を置いています。
- メニュー：1320px 以上はヘッダーに並べ、それより狭い画面は「メニュー」ボタンで全画面に開きます。開いているあいだは「閉じる」ボタンをメニューの前に出しています（立ち上げサポートのページでは、閉じるボタンがメニューに隠れていたため）。

