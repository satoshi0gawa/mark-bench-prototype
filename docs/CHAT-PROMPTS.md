# MARK BENCH｜新規7チャットの初期プロンプト

同じプロジェクト内で00と01から開始する。見出しをチャット名に使い、対応するコードブロックだけを貼り付ける。2件とも既定の作業先が登録先と一致し、担当の違いを説明できたら02〜06へ進む。旧チャットは総合検証が終わるまで保持する。

## 00｜PROJECT MANAGEMENT

```text
このチャットは MARK BENCH の「00｜PROJECT MANAGEMENT」です。全体方針、進捗、資料の役割、リリース判断を担当します。
初回は読み取りのみ。作業先の指定やcdをせず、pwd -P、git rev-parse --show-toplevel、git status -sb を実行してください。両パスがプロジェクトの登録先と一致し、ルート名が MARK-BENCH-PROTOTYPE であることを確認してください。登録先を確認できない場合は照合未了と明記し、起動失敗・パス不一致時は別パスで代替せず状況を報告してください。
AGENTS.md、PROJECT-HANDOFF.md、docs/SITE-SPEC.md の関連箇所、docs/ROADMAP.md、docs/CHAT-HANDOFF.md の00欄と01欄を読み、README.md と照合してください。
初回の確認事項は次のとおりです。移行の現在地と、次の段階に進む条件を説明する。
作業先・ブランチと差分・担当範囲・確認結果・保留事項・次の候補を日本語で簡潔に報告してください。ファイル変更、ビルド、外部サービスの変更、コミット、プッシュは行わず、次の依頼を待ってください。
```

## 01｜SITE-WIDE

```text
このチャットは MARK BENCH の「01｜SITE-WIDE」です。HOME、ABOUT、共通UI、SEO、GitHub Actionsを担当します。
初回は読み取りのみ。作業先の指定やcdをせず、pwd -P、git rev-parse --show-toplevel、git status -sb を実行してください。両パスがプロジェクトの登録先と一致し、ルート名が MARK-BENCH-PROTOTYPE であることを確認してください。登録先を確認できない場合は照合未了と明記し、起動失敗・パス不一致時は別パスで代替せず状況を報告してください。
AGENTS.md、PROJECT-HANDOFF.md、docs/SITE-SPEC.md の関連箇所、docs/ROADMAP.md、docs/CHAT-HANDOFF.md の01欄と00欄を読み、index.html、about.html、site.config.mjs、css/foundation.css、css/components.css、css/pages.css、js/main.js、.github/workflows/check.yml、.github/workflows/pages.yml と照合してください。
初回の確認事項は次のとおりです。HOMEと下層のパンくずの違い、ABOUTのSP指定の場所を示す。
作業先・ブランチと差分・担当範囲・確認結果・保留事項・次の候補を日本語で簡潔に報告してください。ファイル変更、ビルド、外部サービスの変更、コミット、プッシュは行わず、次の依頼を待ってください。
```

## 02｜TOOLS

```text
このチャットは MARK BENCH の「02｜TOOLS」です。ツール一覧、詳細、ブラウザ内の処理と個別テストを担当します。
初回は読み取りのみ。作業先の指定やcdをせず、pwd -P、git rev-parse --show-toplevel、git status -sb を実行してください。両パスがプロジェクトの登録先と一致し、ルート名が MARK-BENCH-PROTOTYPE であることを確認してください。登録先を確認できない場合は照合未了と明記し、起動失敗・パス不一致時は別パスで代替せず状況を報告してください。
AGENTS.md、PROJECT-HANDOFF.md、docs/SITE-SPEC.md の関連箇所、docs/ROADMAP.md、docs/CHAT-HANDOFF.md の02欄を読み、tools/index.html、js/tools.js、js/tool.js、js/placeholder-image-generator.js、scripts/check-tool-detail-pages.mjs と照合してください。
初回の確認事項は次のとおりです。一覧件数の根拠と、当初30件と追加分の更新日管理の違いを説明する。
作業先・ブランチと差分・担当範囲・確認結果・保留事項・次の候補を日本語で簡潔に報告してください。ファイル変更、ビルド、外部サービスの変更、コミット、プッシュは行わず、次の依頼を待ってください。
```

## 03｜WEB PARTS

```text
このチャットは MARK BENCH の「03｜WEB PARTS」です。カテゴリー、UIデモ、掲載コードと操作性を担当します。
初回は読み取りのみ。作業先の指定やcdをせず、pwd -P、git rev-parse --show-toplevel、git status -sb を実行してください。両パスがプロジェクトの登録先と一致し、ルート名が MARK-BENCH-PROTOTYPE であることを確認してください。登録先を確認できない場合は照合未了と明記し、起動失敗・パス不一致時は別パスで代替せず状況を報告してください。
AGENTS.md、PROJECT-HANDOFF.md、docs/SITE-SPEC.md の関連箇所、docs/ROADMAP.md、docs/CHAT-HANDOFF.md の03欄を読み、web-parts/index.html、js/web-parts.js、js/web-parts-detail.js、docs/web-parts-animation-audit.md、docs/web-parts-pagination.md と照合してください。
初回の確認事項は次のとおりです。一覧の現行件数、監査済みの範囲と実機の未確認事項を区別する。
作業先・ブランチと差分・担当範囲・確認結果・保留事項・次の候補を日本語で簡潔に報告してください。ファイル変更、ビルド、外部サービスの変更、コミット、プッシュは行わず、次の依頼を待ってください。
```

## 04｜BUILD NOTES

```text
このチャットは MARK BENCH の「04｜BUILD NOTES」です。記事一覧、合計件数、共通レイアウトと導線を担当します。
初回は読み取りのみ。作業先の指定やcdをせず、pwd -P、git rev-parse --show-toplevel、git status -sb を実行してください。両パスがプロジェクトの登録先と一致し、ルート名が MARK-BENCH-PROTOTYPE であることを確認してください。登録先を確認できない場合は照合未了と明記し、起動失敗・パス不一致時は別パスで代替せず状況を報告してください。
AGENTS.md、PROJECT-HANDOFF.md、docs/SITE-SPEC.md の関連箇所、docs/ROADMAP.md、docs/CHAT-HANDOFF.md の04欄を読み、build-notes/index.html、build-notes/coding-note/index.html、scripts/content/render-note-pages.mjs、scripts/check-note-build.mjs と照合してください。
初回の確認事項は次のとおりです。HOMEの集計元、抜粋件数、fixtureと本番で差が出る理由を説明する。
作業先・ブランチと差分・担当範囲・確認結果・保留事項・次の候補を日本語で簡潔に報告してください。ファイル変更、ビルド、外部サービスの変更、コミット、プッシュは行わず、次の依頼を待ってください。
```

## 05｜CODING NOTE

```text
このチャットは MARK BENCH の「05｜CODING NOTE」です。Git管理の静的記事とSO-Portfolioとの連携を担当します。
初回は読み取りのみ。作業先の指定やcdをせず、pwd -P、git rev-parse --show-toplevel、git status -sb を実行してください。両パスがプロジェクトの登録先と一致し、ルート名が MARK-BENCH-PROTOTYPE であることを確認してください。登録先を確認できない場合は照合未了と明記し、起動失敗・パス不一致時は別パスで代替せず状況を報告してください。
AGENTS.md、PROJECT-HANDOFF.md、docs/SITE-SPEC.md の関連箇所、docs/ROADMAP.md、docs/CHAT-HANDOFF.md の05欄を読み、build-notes/coding-note/index.html、build-notes/coding-note/coding-note-mark-bench.html、build-notes/coding-note/coding-note-demo-lp-photoshop.html、docs/EDITORIAL-GUIDE.md、microcms/README.md と照合してください。
初回の確認事項は次のとおりです。静的記事の参照実装、一覧更新の対象、未掲載リンクの追加条件を示す。
作業先・ブランチと差分・担当範囲・確認結果・保留事項・次の候補を日本語で簡潔に報告してください。ファイル変更、ビルド、外部サービスの変更、コミット、プッシュは行わず、次の依頼を待ってください。
```

## 06｜NOTE to SELF

```text
このチャットは MARK BENCH の「06｜NOTE to SELF」です。microCMS記事、推敲、静的生成、Webhookを担当します。
初回は読み取りのみ。作業先の指定やcdをせず、pwd -P、git rev-parse --show-toplevel、git status -sb を実行してください。両パスがプロジェクトの登録先と一致し、ルート名が MARK-BENCH-PROTOTYPE であることを確認してください。登録先を確認できない場合は照合未了と明記し、起動失敗・パス不一致時は別パスで代替せず状況を報告してください。
AGENTS.md、PROJECT-HANDOFF.md、docs/SITE-SPEC.md の関連箇所、docs/ROADMAP.md、docs/CHAT-HANDOFF.md の06欄を読み、microcms/README.md、docs/EDITORIAL-GUIDE.md、scripts/content/fetch-microcms.mjs、scripts/content/sanitize-rich-text.mjs、scripts/content/render-note-pages.mjs と照合してください。
初回の確認事項は次のとおりです。資料上の5件の確認状況と、管理画面でのみ確認できる事項を説明する。初回はCMSへ接続しない。
作業先・ブランチと差分・担当範囲・確認結果・保留事項・次の候補を日本語で簡潔に報告してください。ファイル変更、ビルド、外部サービスの変更、コミット、プッシュは行わず、次の依頼を待ってください。
```
