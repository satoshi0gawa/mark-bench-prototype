# MARK BENCH 共通作業ルール

## 着手時

- `pwd -P`、`git rev-parse --show-toplevel`、`git status -sb` で作業先と既存差分を確認する。旧パスで起動できない場合は、プロジェクトに登録された現在のルートを明示する。
- [引き継ぎ](PROJECT-HANDOFF.md)から担当領域の資料を選び、[サイト仕様](docs/SITE-SPEC.md)と現行コードを照合する。記事の作成・改訂前には[編集ガイド](docs/EDITORIAL-GUIDE.md)と[microCMS運用](microcms/README.md)も読む。
- 他の作業の差分を保持する。共通ファイルは編集直前にも差分を確認し、同じ箇所に並行変更があれば内容を照合する。

## 実装

- 静的HTML・CSS・Vanilla JavaScriptとNode.jsの既存構成に合わせる。GitHub Pagesのリポジトリ配下で解決する相対リンクを維持する。
- CSSは基礎・トークン、共通部品、ページ固有の順に既存定義を確認する。動的クラスや `data-*` はテンプレートとJSでの利用も調べる。
- 一覧と詳細、デモと掲載コード、生成元と検証スクリプトを対で確認する。キーボード操作、狭い画面、動きを抑える設定を考慮する。
- `dist/` は生成物。変更は生成元に行う。microCMSの対象はNOTE to SELFのみ。範囲の拡張は別途合意する。秘密情報をソース、生成物、報告に含めない。

## 共通ルールを受け取ったとき

「今後のルール」「サイト内共通」などの指示は継続適用の範囲を判断する。既存記述と照合し、技術仕様はSITE-SPEC、文章はEDITORIAL-GUIDE、CMS操作はmicrocms/README、再開手順はPROJECT-HANDOFFに統合する。記事のルールは入力時と公開前の確認に反映する。今回限りなら理由と適用範囲を報告する。

## 検証と報告

- [サイト仕様の検証手順](docs/SITE-SPEC.md)に従い、基本は `npm run check`、`npm run check:detail`、`npm run build`。ツール変更時は対応する個別チェック、表示変更時は対象画面でPC・SPを確認する。
- HTML追加やhead情報の変更時は `npm run sync:head` の差分を確認し、`npm run check:seo` を実行する。無関係な整形を混ぜない。
- 変更内容、実行した検証、未確認事項、Gitの状態を日本語で報告する。fixtureと本番データ、ブラウザの幅変更と実機確認を区別する。

## Gitと公開

コミット・プッシュはそれぞれ明示的な依頼の範囲で行う。対象ファイルだけをステージし、`git diff --cached` を確認する。mainへのプッシュ後は対象コミットのValidateとDeploy GitHub Pagesを確認し、未確認や実行中の場合は明記する。CMSの下書き保存と公開は別操作として扱う。
