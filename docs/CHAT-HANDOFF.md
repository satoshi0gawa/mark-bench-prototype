# MARK BENCH｜旧6チャットの引き継ぎ

PHASE 03の移行記録。基準は `b9f6dbeb`。01〜06が旧チャットに対応し、01の管理業務のみ00に分けた。件数は移行時点の記録。最新仕様は[サイト仕様](SITE-SPEC.md)、優先順位は[ロードマップ](ROADMAP.md)を参照する。検証欄は次の変更時に使う。

## 00｜PROJECT MANAGEMENT

旧SITE-WIDEから新設。全体方針、進捗、資料の役割、リリース判断を担当。

[docs/ROADMAP.md](ROADMAP.md) · [PROJECT-HANDOFF.md](../PROJECT-HANDOFF.md) · [README.md](../README.md)

- **実装・判断**　フォルダの移動と大文字化は完了。旧6チャットの既定パスは旧環境のまま。PHASE 02は b9f6dbeb でValidate・Deploy GitHub Pagesとも成功。
- **保留・次の作業**　00と01の作業先が一致した後に02〜06を開始。READMEの画面例・公開フロー・リリース区分とタグは保留。
- **検証**　全7件の初回報告を集約し、旧6件の保留事項に引き継ぎ先があるか照合する。

## 01｜SITE-WIDE

旧 MARK BENCH — SITE-WIDE。HOME、ABOUT、共通UI、SEO、GitHub Actionsを担当。

[index.html](../index.html) · [about.html](../about.html) · [site.config.mjs](../site.config.mjs) · [css/foundation.css](../css/foundation.css) · [css/components.css](../css/components.css) · [css/pages.css](../css/pages.css) · [js/main.js](../js/main.js) · [.github/workflows/check.yml](../.github/workflows/check.yml) · [.github/workflows/pages.yml](../.github/workflows/pages.yml)

- **実装・判断**　シルバー配色と明るい面の入力境界を導入。HOMEのMARK BENCHは濃色・太字・下線なしのリンク。下層の先頭はHOMEで上位リンクは常時下線。ABOUTの640px以下ではラベル上に0.75remを確保。Notion対策でApple Touch Iconを別名で配信し旧URLも維持。
- **保留・次の作業**　ABOUTの長文表示と新規Notionブックマークのアイコン取得元は再確認候補。
- **検証**　375pxと640px前後で説明文、ラベル、罫線の間隔を確認。head変更時は静的・CMS生成両方の参照先と npm run check:seo を確認。

## 02｜TOOLS

旧 TOOLS｜ツール実装。ツール一覧、詳細、ブラウザ内の処理と個別テストを担当。

[tools/index.html](../tools/index.html) · [js/tools.js](../js/tools.js) · [js/tool.js](../js/tool.js) · [js/placeholder-image-generator.js](../js/placeholder-image-generator.js) · [scripts/check-tool-detail-pages.mjs](../scripts/check-tool-detail-pages.mjs)

- **実装・判断**　移行時は31件。ダミー画像作成を画像変換ツールの直前に配置し、プリセット名を用途別に変更。非対応形式では別形式の保存を防ぐ。当初30件の日付はIDごとに固定し、追加分は個別設定。
- **保留・次の作業**　タッチ操作の実機確認範囲を整理。新規追加時はカード、詳細、JS定義、検証対象を同期する。
- **検証**　npm run check:tools-count、npm run check:detail と該当する個別検証。画像生成は npm run check:placeholder-image に加え保存寸法と形式も確認。

## 03｜WEB PARTS

旧 WEB PARTS｜個別パーツ実装。カテゴリー、UIデモ、掲載コードと操作性を担当。

[web-parts/index.html](../web-parts/index.html) · [js/web-parts.js](../js/web-parts.js) · [js/web-parts-detail.js](../js/web-parts-detail.js) · [docs/web-parts-animation-audit.md](web-parts-animation-audit.md) · [docs/web-parts-pagination.md](web-parts-pagination.md)

- **実装・判断**　移行時は36カテゴリー・434パターン。Vanilla JS版とSplide版のSLIDERを分離。BREADCRUMBは8種。LOADINGのストライプバーを黄色に変更し掲載CSSも同期。CATEGORYとカードの順序を揃える。
- **保留・次の作業**　FEEDBACK・MOTIONのiPhone実機確認を優先。コード監査を全デモ実機確認として扱わない。CMS記事は06へ。
- **検証**　デモと掲載コード単体、COPY、キーボード、動きの抑制、内部スクロールと再生を確認。npm run check:parts-count、npm run check:text-effect、npm run check:parts-viewport。

## 04｜BUILD NOTES

旧 BUILD NOTES｜一覧・総合。記事一覧、合計件数、共通レイアウトと導線を担当。

[build-notes/index.html](../build-notes/index.html) · [build-notes/coding-note/index.html](../build-notes/coding-note/index.html) · [scripts/content/render-note-pages.mjs](../scripts/content/render-note-pages.mjs) · [scripts/check-note-build.mjs](../scripts/check-note-build.mjs)

- **実装・判断**　CODING NOTEを先に表示し最新2件を抜粋。HOMEは静的一覧の全カードと生成対象のNOTE to SELFを合算。移行時のfixtureは5＋3で08 NOTES。タッチでスワイプ後にカードの反転が残る問題を修正。
- **保留・次の作業**　記事増加時の一覧分割は保留。本文の変更は05・06と分担する。
- **検証**　npm run build 後にHOMEと両一覧の件数・順序を照合。PCのホバー、タッチ後の色、キーボードフォーカスを確認。

## 05｜CODING NOTE

旧 CODING NOTE｜Git管理の静的ページ。Git管理の静的記事とSO-Portfolioとの連携を担当。

[build-notes/coding-note/index.html](../build-notes/coding-note/index.html) · [build-notes/coding-note/coding-note-mark-bench.html](../build-notes/coding-note/coding-note-mark-bench.html) · [build-notes/coding-note/coding-note-demo-lp-photoshop.html](../build-notes/coding-note/coding-note-demo-lp-photoshop.html) · [docs/EDITORIAL-GUIDE.md](EDITORIAL-GUIDE.md) · [microcms/README.md](../microcms/README.md)

- **実装・判断**　移行時は5記事。制作情報をSO-Portfolioと共有し、担当範囲・支援・検証根拠を明示。公開日の降順、同日は既存順。記事と両一覧の行間、閉じ括弧後の余白を調整済み。
- **保留・次の作業**　酒田工務店LPのPORTFOLIOとPhotoshop TIPSは対象ページへ直接到達できた場合に追加。認証情報は転記しない。
- **検証**　H1・パンくず・両一覧・日付・句点改行・リンク矢印をPCとSPで照合。04と先頭2件を確認し、head同期後の差分とSEOを検証。

## 06｜NOTE to SELF

旧 NOTE to SELF｜microCMS管理。microCMS記事、推敲、静的生成、Webhookを担当。

[microcms/README.md](../microcms/README.md) · [docs/EDITORIAL-GUIDE.md](EDITORIAL-GUIDE.md) · [scripts/content/fetch-microcms.mjs](../scripts/content/fetch-microcms.mjs) · [scripts/content/sanitize-rich-text.mjs](../scripts/content/sanitize-rich-text.mjs) · [scripts/content/render-note-pages.mjs](../scripts/content/render-note-pages.mjs)

- **実装・判断**　学習記録は「である調」。本人の操作と実装の説明を区別。WEB PARTS記事では公開用REFERENCESと調査資料を分け、内部導線は関連CTAに集約。旧WEB PARTSチャットのCMS原稿も担当。
- **保留・次の作業**　SLIDERの下書きは、表題・概要・本人の制作過程とCodexの支援範囲を推敲し、関連CTAを確認する。
- **検証**　生成変更時は npm run check:content、npm run check:sanitize、npm run check:cms-fetch とfixtureビルド。公開後はWebhook、配信結果、記事、一覧、CTAを確認。

### 06の公開状況

旧履歴で下書き保存された5件について、PHASE 03の[公開一覧](https://satoshi0gawa.github.io/mark-bench-prototype/build-notes/note-to-self/)との照合後、06がmicroCMS管理画面の一覧と記事詳細を読み取り確認した。保存・公開・破棄は行っていない。

| 記事 | 公開一覧 | 管理画面での状態 | 改訂下書き | 推敲状況 |
| --- | --- | --- | --- | --- |
| SLIDER | 該当表題なし | 下書き中（公開版なし） | 対象外 | 要推敲 |
| アコーディオン | 掲載あり | 公開中 | なし | 反映済みと判断 |
| JSタブ切り替え | 掲載あり | 公開中 | なし | 反映済みと判断 |
| ヘッドレスCMSを学ぶ理由 | 掲載あり | 公開中 | なし | 反映済みと判断 |
| 従来型CMSとヘッドレスCMSの違い | 掲載あり | 公開中 | なし | 反映済みと判断 |
