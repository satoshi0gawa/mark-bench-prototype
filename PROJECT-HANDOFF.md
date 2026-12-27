# MARK BENCH 引き継ぎ

[公開サイト](https://satoshi0gawa.github.io/mark-bench-prototype/) · [概要](README.md) · [共通作業ルール](AGENTS.md) · [サイト仕様](docs/SITE-SPEC.md) · [進捗・保留事項](docs/ROADMAP.md)

## 新しいチャットで最初に行うこと

作業先を指定せず、次の3コマンドを実行する。

```sh
pwd -P
git rev-parse --show-toplevel
git status -sb
```

プロジェクトに登録されたフォルダとGitルートの実体が一致することを確認する。ローカル名は `MARK-BENCH-PROTOTYPE`、公開URLのリポジトリ名は小文字の `mark-bench-prototype`。フォルダ名の変更に合わせて公開URLを書き換えない。

旧チャットで起動できない場合は現在のルートを明示して作業できるが、既定の作業先の確認は新規チャットで行う。既存差分と担当領域を確認し、ロードマップの未完了事項と対象コードを照合してから着手する。

## 担当別の入口

移行時は[旧6チャットの引き継ぎ](docs/CHAT-HANDOFF.md)を参照し、[新規7チャットの初期プロンプト](docs/CHAT-PROMPTS.md)を担当別に使用する。

| チャット | 担当 | 主な参照先 |
| --- | --- | --- |
| 00 PROJECT MANAGEMENT | 方針、進捗、仕様決定、リリース | [ロードマップ](docs/ROADMAP.md)、[サイト仕様](docs/SITE-SPEC.md) |
| 01 SITE-WIDE | HOME、ABOUT、共通UI、SEO、公開処理 | `index.html`、`about.html`、`css/{foundation,components,pages}.css`、`js/main.js`、`site.config.mjs`、`.github/workflows/` |
| 02 TOOLS | 一覧、ツール実装、個別検証 | `tools/`、`js/tools.js`、`js/tool.js`、[検証コマンド](package.json) |
| 03 WEB PARTS | カテゴリー、デモ、掲載コード | [一覧](web-parts/index.html)、[アニメーション監査](docs/web-parts-animation-audit.md)、[ページネーション設計](docs/web-parts-pagination.md) |
| 04 BUILD NOTES | 記事一覧、集計、共通導線 | [一覧](build-notes/index.html)、[生成処理](scripts/content/render-note-pages.mjs) |
| 05 CODING NOTE | Git管理の静的記事 | [記事一覧](build-notes/coding-note/index.html)、[記事編集ガイド](docs/EDITORIAL-GUIDE.md) |
| 06 NOTE to SELF | microCMS記事、生成、Webhook | [CMS運用](microcms/README.md)、[記事編集ガイド](docs/EDITORIAL-GUIDE.md) |

## 検証と公開

Node.jsの要件は[package.json](package.json)を確認し、初回や依存関係の再構築時は `npm ci` を実行する。検証手順は[共通作業ルール](AGENTS.md)とサイト仕様の第7章を参照する。ローカルの標準ビルドはfixtureを使用する。公開時はGitHub ActionsがmicroCMSからNOTE to SELFを取得し、GitHub Pagesへ配信する。

導入時の判断は[CMS導入メモ](MICROCMS-INTEGRATION-MEMO.md)、旧Git履歴と公開移行の記録は[移行監査](docs/github-pages-migration-audit.md)を参照する。
