# MARK BENCH サイト仕様・開発運用

この文書は、MARK BENCHの現行実装と開発・公開手順の正本です。公開READMEには概要だけを残し、変わりやすい技術仕様と運用情報をここで管理します。

## 1. サイト概要

- サイト名：MARK BENCH
- 公開URL：<https://satoshi0gawa.github.io/mark-bench-prototype/>
- 目的：Web制作で使うツール、再利用可能なUIパーツ、制作・運用メモの集約
- フロントエンド：HTML / CSS / Vanilla JavaScript
- 静的生成：Node.js
- ホスティング：GitHub Pages

## 2. コンテンツと管理元

| セクション | 管理方法 | 主な配置 |
| --- | --- | --- |
| TOOLS | Git上の静的HTML・JavaScript | `tools/` |
| WEB PARTS | Git上の静的HTML・CSS・JavaScript | `web-parts/` |
| CODING NOTE | 個別の静的HTML | `build-notes/coding-note/` |
| NOTE to SELF | microCMSを正本として静的生成 | `build-notes/note-to-self/` |
| ABOUT | Git上の静的HTML | `about.html` |

microCMSの管理対象は`NOTE to SELF`だけです。CODING NOTE、TOOLS、WEB PARTS、ABOUTはGit側で管理します。`dist/`はビルド生成物のため直接編集しません。

## 3. ディレクトリと編集責務

```text
/
├── assets/                         画像、アイコン、OG画像
├── build-notes/
│   ├── coding-note/                静的な実装メモ
│   └── note-to-self/               microCMS生成記事
├── css/
│   ├── foundation.css              トークン、リセット、基礎スタイル
│   ├── components.css              共通UIコンポーネント
│   ├── pages.css                   ページ固有レイアウト
│   ├── tools.css                   TOOLS固有スタイル
│   └── web-parts.css               WEB PARTS固有スタイル
├── docs/                            現行仕様と監査記録
├── js/
│   ├── main.js                     共通ナビゲーション、表示制御
│   ├── tools.js                    TOOLS一覧
│   └── tool.js                     TOOLS詳細共通処理
├── microcms/                       スキーマ例、Fixture、運用資料
├── scripts/                        検証、head同期、静的生成
├── tools/                          ツール一覧・詳細ページ
├── web-parts/                      UIパーツ一覧・詳細ページ
├── site.config.mjs                 URL、SEO、favicon等の共通設定
└── package.json                    実行スクリプトと依存関係
```

### 編集時の基本方針

- 色、フォント、余白などの共通値は`css/foundation.css`のトークンを優先する
- 複数ページで使うUIは`css/components.css`へ置く
- ページ固有の構造調整は`css/pages.css`または専用CSSへ置く
- GitHub Pagesのリポジトリ配下URLを考慮し、ルート絶対パスへの一括置換を避ける
- 動的クラスや`data-*`属性をJavaScriptが参照しているため、未使用判定だけで一括削除しない

## 4. サイト共通デザイン・UI

### タイポグラフィ

- UI・英数字：Space Mono
- 日本語：BIZ UDPGothic
- フォントはGoogle Fontsから読み込む

### カラー

- 主色：ネイビー
- アクセント：黄色
- 背景、境界線、テキスト、状態色は共通トークンから参照する
- 基本背景はシルバーグレーの `#E6E6E9`（`--color-background`）、区切り罫線は `#BDC2CB`（`--color-grid`）、補助文字は `#515C70`（`--color-text-subtle`）とする
- WEB PARTS一覧の検索欄とFORMデモの入力境界には `#788395`（`--color-input-border`）を使う
- 一覧ページのアイテムグリッドは、区切り面に`--color-item-grid-background`、通常アイテムに`--color-item-background`、補助アイテムに`--color-item-background-muted`を使用する
- 通常文字と背景のコントラストを確保し、色だけに依存した状態表現を避ける

### レイアウト

- PC：左側パンくずレール、中央メインエリア、右側サイトナビゲーション
- Tablet以下：上部パンくずと横並びナビゲーションへ切り替え
- 最小表示幅：320px
- コードやテーブルなど幅を持つ要素は、ページ全体ではなく要素内で横スクロールさせる。ただしWEB PARTSのSPコード表示は、下記の折り返し・縦スクロール仕様を適用する

### インタラクションとアクセシビリティ

- キーボードだけで主要操作を完了できる状態を保つ
- フォーカス表示を消さない
- リンクとボタンは役割に応じたHTML要素を使う
- ホバー時の色変更と矢印移動は共通トランジションを使う
- `prefers-reduced-motion`では不要なアニメーションを省略する

## 5. ページ別仕様

### TOOLS

- 一覧はカテゴリとキーワードで絞り込める
- ツール処理は原則ブラウザ内で完結し、入力内容を外部送信しない
- 詳細ページはツール本体、使い方、仕様、共通フッターで構成する
- 詳細ページの`dl.tool-header__meta`は`--page-gutter`内に配置し、左右端と項目間に共通の区切り線を表示する。全項目の内側余白は1.25remで統一し、先頭のSTATUSも同じ左余白を持たせる。PC・Tabletは4列、SPは1列とし、SPでも左右端の罫線と余白を維持する
- ツール追加時は一覧カード、件数、対応する検証スクリプトも更新する
- `Placeholder Image Generator`（`tools/placeholder-image-generator.html`／ダミー画像作成）はIMAGEカテゴリに置く。[placehold.jp](https://placehold.jp/)の寸法・プリセット・色・文字の設定を参考にし、外部の画像生成URLや任意CSSを使わず、ブラウザ内で生成と保存を行う。初期値は800×450pxとPNG。各辺1〜4,096px、8,388,608画素まで。テキストは単一行・120 UTF-16コード単位までで、空欄は寸法表示、「テキストなし」は単色画像。文字サイズは自動または1〜512pxで、画像内に収まるよう縮小する
- ダミー画像の書き出しはPNG・SVG、ブラウザでエンコードできる場合はJPEG・WebP・AVIF。SVGは外部依存のないテキストと矩形、ラスター形式はCanvasを使う。非対応形式は無効化し、出力のMIMEが要求と異なる場合は保存させない。JPEG・WebP・AVIFの品質は10〜100%。SAMPLE・CLEAR・プレビュー・容量表示・DOWNLOAD IMAGE・保存ファイル名を参照するCOPY HTMLを備える。検証は`npm run check:placeholder-image`（共通チェックにも含む）
- LAST UPDATEDの初回割り当ては当初の30ツールが対象。2026/07/24（金）を基準とし、当時の一覧順で翌7/25（土）から11/01（日）まで土・日に1件ずつ割り当てた。日付はIDに紐付け、一覧の並べ替えで振り直さない。
- 後から追加するツールは初回の割り当て表に含めず、個別に決定した日付を `js/tool.js` の `updated` と詳細HTMLの `data-tool-updated` に同じ `YYYY.MM.DD` 形式で設定する。例としてPlaceholder Image Generatorは `2026.11.16`。 `npm run check:detail` は当初30件の割り当てを検証し、全ツールで日付定義の有無とHTMLとの一致を検証する。
- `CSS Minifier`の圧縮結果欄（`textarea[data-minifier-output]`）は背景色`#e5e7eb`・文字色`#18243b`とする
- `CSS Minifier`（`tools/css-minifier.html`／CSS圧縮）はCSSカテゴリの先頭に置く。CSSを入力後180msで自動圧縮し、SAMPLE・CLEAR・COPY CSS、ライセンスコメント保持（初期ON）・末尾セミコロン省略（初期ON）、文字数・UTF-8バイト数・削減バイト数・削減率を表示する。上限100,000文字・括弧128段で、空欄・構文エラー・上限超過時は古い結果を消してCOPYを無効にする。エラーは行・列付きで表示し、IME変換中は処理を待つ。CLEARは入力と設定を初期化し「表示内容をリセットしました。」を通知する。処理・コピーはブラウザ内で完結し、入力CSSを実行・描画しない
- CSS圧縮は固定版`css-tree` 3.2.1（MIT）のローカル配布を使う。字句解析で括弧・文字列・URL・コメントの閉じ忘れを検出し、構文木から空白を削減する。通常の子孫セレクター・calc演算子・文字列・URL・ネスト・@layer等を保持し、数値／色の短縮、ルール統合・並べ替え・互換性変換は行わない。CSS変数や未解析のRaw値は空白・コメントを含めて保持するため、コメント削除設定の対象外。プロパティ値の妥当性やブラウザ互換性の判定、SCSS／Less、ソースマップ再生成は対象外。一般コメントとsourceMappingURLコメントは除去し、`/*!`コメントは既定で保持する。参考は[WebToolBox](https://wtoolbox.net/src/tools/css/css-minifier/)の操作・集計構成と[CSSTree公式](https://github.com/csstree/csstree)。ベンダー更新は依存版を固定して`npm run sync:minifier-engine`を実行し、同梱MITライセンスを維持する。検証は`npm run check:minifier`
- HOMEのTOOLS件数は`tools/index.html`の`article[data-tool-card]`を正本とし、ビルド時に`dist/index.html`の`span[data-tools-count]`へ自動生成する。Fixture・CMSビルドの両方で適用し、生成後にカード数との一致を検証する。`npm run dev`も同じ生成処理でHOMEを配信するため、ツール追加時にHOMEの数値を手動更新する必要はない。ファイルを直接開いた場合の件数はソース内の初期表示値であり、自動生成の対象外。件数生成の検証は`npm run check:tools-count`（`npm run check`にも含む）
- `Border Radius Generator`（`tools/border-radius-generator.html`／角丸生成）は全角統一・4隅個別・楕円8値の3モード、px／%の単位、幅・高さ、図形色（初期値#e5e7eb）・プレビュー背景色、6プリセットを持つ。スライダーと数値入力を同期し、半径は0〜500px／0〜100%、寸法は80〜480pxの整数を受け付ける。モード・単位切替は入力値を保持し、単位を換算しない。非表示の半径は検証から除外する。無効値では出力・プレビューを消してCOPYを無効にする。CSS・HTMLは`radius-shape`（`c-`なし）で出力し、幅・高さ・選択した図形色を含める。プレビュー背景色は出力対象外。プレビュー下の宣言・補足段落は設けず、表示領域を設定パネルの高さまで広げる。「角丸の仕様と出力の範囲」セクションは設けない。CLEARは初期設定へ戻して既存ジェネレーターと同じ通知を表示する。検証は`npm run check:radius`
- 角丸は左上→右上→右下→左下の順で1〜4値へ短縮し、楕円は水平値／垂直値の構文で出力する。%の基準は水平が幅・垂直が高さであり、隣接半径の合計が辺を超える場合はブラウザが同比率で縮小する。プレビューにも指定CSSをそのまま適用し、指定値を勝手に切り詰めない。仕様参照は[MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-radius)と[W3C](https://www.w3.org/TR/css-backgrounds-3/#corner-overlap)、機能・構図の参考は[WebToolBox](https://wtoolbox.net/src/tools/css/border-radius-gen/)。デザイン・コードはMARK BENCH向けに構成する
- `CSS Grid Generator`（`tools/css-grid-generator.html`／CSS Grid生成）はFlexbox Generatorと同じ操作・レイアウトを使う。固定列数（1〜12）、固定幅、auto-fit／auto-fill、明示行（1〜12）、行のminmax／固定px／fr、行列別gap、items／contentの整列、auto-flow、先頭アイテムのspanを設定し、`grid-layout`／`grid-layout__item`でCSS・HTMLを出力する。`c-`接頭辞は付けない。48アイテムまで対応し、不足トラックは明示したgrid-auto-rows／columnsで追加する。自動列の最小値はmin(指定px, 100%)とし、自動列時は列数・列spanを無効化する。無効値では出力・プレビューを消してCOPYを無効にする。CLEAR通知はFlexbox版と同じ。検証は`npm run check:grid`
- Grid仕様は2026-11-07に[W3C Level 2](https://www.w3.org/TR/css-grid-2/)・[Level 3](https://www.w3.org/TR/css-grid-3/)とMDNの[repeat()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/repeat)・[auto-flow](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/grid-auto-flow)・[grid lanes](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Grid_lanes)を確認した。Level 2のsubgridは親トラック共有用で、単一コンテナの本ツールでは出力しない。Level 3のgrid lanesは草案・実験段階として出力対象外。denseで見た目とDOM・Tab順が異なり得ることを表示する。機能参考は[WebToolBox](https://wtoolbox.net/src/tools/css/grid-gen/)、概念参考は[ICS MEDIA](https://ics.media/entry/15649/)とし、デザイン・コードは複製しない
- Flexbox Generatorの出力コードには`c-`接頭辞を付けない。コンテナは`flex-layout`、子要素は`flex-layout__item`とし、CSS・HTMLのクラス名を一致させる
- `Flexbox Generator`（`tools/flexbox-generator.html`／Flexbox生成）はCSSカテゴリに配置する。方向・主軸／交差軸の整列・折り返し・align-content・gap・paddingと、共通のflex-basis／grow／shrink、1〜24個のアイテムを調整し、CSSとHTMLを生成する。CARDS・CENTER・HEADER・STACKの4プリセットを収録する。固定高さ（160〜640px）も出力し、プレビューの色と番号の装飾は出力へ含めない。逆順表示でもDOM順は変わらず、実コンテンツの読み順・はみ出しは利用先で確認する
- Flexbox Generatorの数値は範囲内の整数のみを受け付ける。空欄・無効値では項目別エラーと集計状態を表示し、出力・プレビューを消してCOPYを無効にする。CLEARは初期設定へ戻して「表示内容をリセットしました。」を通知する。既存ツールのCLEAR通知は維持する。検証は`npm run check:flexbox`を使用する。参考資料は[WebToolBoxのFlexbox生成](https://wtoolbox.net/src/tools/css/flexbox-gen/)とし、機能の調査だけに使用し、UIとコードはMARK BENCH向けに作成する

### WEB PARTS

- 一覧でカテゴリ、パターン数、状態を管理する
- HOMEのWEB PARTSカテゴリ件数は`web-parts/index.html`の`.parts-card[data-part-category]`を正本とし、ビルド時に`dist/index.html`の`span[data-web-parts-count]`へ自動生成する。READY・準備中を含む全カードを集計し、コメント・スクリプト・テンプレート内の見本は除外する。Fixture・CMSビルドとも生成後にカード数との一致を検証する。`npm run dev`も同じ処理を適用するため、カテゴリ追加時にHOMEの数値を手動更新する必要はない。ファイルを直接開いた場合はソース内の初期表示値となる。`npm run check:parts-count`（`npm run check`にも含む）で追加・削除・不一致の検出と一覧のCATEGORIESとの一致を確認する
- TEXT-EFFECTの一度だけ再生する演出（スクランブル、文字出現、ハイライト、集合、タイプライター、行表示）はページ読み込み時に開始せず、各デモ要素が初めて画面内へ入ったときに開始する。交差率35%・画面下端の10%内側を目安に判定し、セクション全体の高さに依存させない。既存のクリック・REPLAYによる再生は維持し、文字・行の再生前は遷移を一時停止して初期状態へ確実に戻す。動きを減らす設定では完成状態を即時表示し、IntersectionObserver非対応時は即時開始する。掲載コードにも単独動作する同じ開始・再生処理を含める。検証は`npm run check:text-effect`（`check`にも含む）
- WEB PARTSの一回限りの自動演出は、セクション全体ではなく演出要素の表示位置を基準に開始し、掲載コードも同じ開始条件にする。COUNTERの数値2種・円形進捗・数字ロールは交差率35%／下端10%内側で初回開始する。SCROLL-REVEALの出現9種はブラウザの表示領域と内部スクロール領域の両方で判定し、交差率45%以上で表示する。ONCEでもREPLAYで監視を再登録する。時計・期限などの情報更新、ループ、操作開始型は区別する。調査範囲と分類は[開始処理の点検](web-parts-animation-audit.md)、回帰検証は`npm run check:parts-viewport`（`check`にも含む）を参照する
- 一覧の初期順は、案件をまたいだ採用場面の広さ、主要操作・情報理解への寄与、再利用のしやすさから判断する実務優先順とする。アクセス解析等の実測順位ではなく編集上の推定とし、基礎的な情報表示・入力、ナビゲーション・開閉、状態表示、実用補助・スライダー、レイアウト・操作表現、任意の装飾・演出の順を目安にする。上位はHEADING・BUTTON・CARD・LIST・CSS-FORM・FORM・TABLEとする
- CATEGORYと一覧カードは同じDOM順に揃え、視覚表示・キーボード移動・読み上げの順を一致させる。正確な並び順は`web-parts/index.html`を正本とし、新規パーツも用途と優先度に応じた位置へ追加する。絞り込み後も元の優先順を維持する
- 詳細ページの掲載コードは`c-`接頭辞とBEM形式で統一する
- JSなしページはHTML・CSS、JSありページはHTML・CSS・JavaScriptを掲載する
- コード領域は固定高とし、641px以上では内容が収まらない場合だけ領域内で縦横スクロールする。SP（640px以下）はHTML・CSS・JavaScriptと共通スタイルを含む全コードブロックを折り返し表示し、縦スクロールのみとする。改行・インデントは保ち、長いURLや識別子も必要に応じて折り返す。COPYは表示上の折り返しを含めず、元のコードをコピーする
- PCは2列、1279px以下は1列表示を基本とする
- 詳細ページ追加時は`web-parts/index.html`のカテゴリ、総パターン数、READY / PLANNED、一覧下部件数を同時に更新する。一覧を正本とし、引き継ぎ文書へ固定件数を重複記載しない
- 外部ライブラリを使う詳細ページは、ヘッダーの`DEPENDENCY`へ名称と固定バージョンを表示し、CDN URLも同じバージョンへ固定する
- `FEEDBACK`（`web-parts/feedback.html`）は状態の理解と次の操作に特化する。空状態、権限制限、利用上限、複数工程、部分失敗の再試行、満足度評価の6パターンを収録し、ALERT・TOASTの通知表現やLOADINGの待機表現と区分する。権限・処理・回答はブラウザ内の模擬動作であり、実際の認可・外部送信は行わない
- `MOTION`（`web-parts/motion.html`）は配置と内容の変化を伝える動きに特化する。並び替え、高さ補間、共有要素遷移、絞り込み時の入退場と再配置、SVGライン描画、経路移動の6パターンを収録する。SCROLL-REVEALのスクロール出現やCLICK-EFFECTSの操作反応と区分し、動きを減らす設定では最終状態を即時表示する
- 広義の`NAVIGATION`準備中カテゴリは除去済み。HAMBURGER MENUやDROPDOWNは個別用途のカテゴリとして維持し、パンくず・ページネーション等を追加する場合も用途別に分類する
- `BREADCRUMB`（`web-parts/breadcrumb.html`）は、スラッシュ・線の矢印・塗りつぶし矢印の区切り3種と、淡色・濃色の矢印帯2種を収録する。[CSS Stockの参照例](https://pote-chil.com/css-stock/ja/breadcrumb)をもとに、MARK BENCHの配色とテキストラベルで構成する。追加の独自パターンは`PRACTICAL`として、SPで親階層へ戻る（640px以下）・中間階層を`details`で省略／展開・長い現在地名を独立行に表示する3種を収録する。省略／展開のデモは実在するHOME→WEB PARTS→BREADCRUMBの階層で示し、中間リンクを増やしても展開領域が自然に伸びる構造にする。デモはHTMLとCSSで動作し、祖先リンクと現在地をセマンティックに区別する。KEYWORDS・検索・COPYは詳細共通スクリプトで処理する
- FEEDBACK・MOTIONの過去の検証では1440px・1024px・390pxでデモの収まりと横溢れ、全デモ操作、KEYWORDS、全コードのCOPY、キーボード操作とコンソールエラーを確認済み。掲載コードだけの独立ページでも動作確認し、動きを抑える分岐は検証用に`matchMedia`の戻り値を再現して確認した。iPhone実機での確認は別途行う
- FEEDBACK・MOTIONの掲載HTML・CSS・JavaScriptは実際のデモと同じ一式を維持する。各CSSブロックは単独利用に必要な基礎設定を含み、共通スタイルセクションは基礎設定の参照用とする
- BREADCRUMBのプレビュー・コード領域の高さは詳細ページ共通設定に揃える。プレビューはPC・小型ノートPCで`13rem`、SPで`11rem`。内容に応じた高さの拡張は「中間階層を省略・展開」のプレビューだけに適用する
- `PAGINATION`（`web-parts/pagination.html`）は番号リンク、中間省略、前後＋現在位置、先頭・末尾移動、表示範囲＋総件数、記事タイトル付き前後リンクの6パターン。分類・調査元・検証方針は[ページネーションの設計](web-parts-pagination.md)を参照する。デモはVanilla JavaScriptでサンプルのページ情報を切り替え、パターン別のURLクエリとブラウザ履歴を同期する。現在ページには`aria-current="page"`、移動できない前後リンクにはリンクを持たない`span`と`aria-disabled="true"`を使用する。KEYWORDS・検索・COPYは詳細共通スクリプトを使い、掲載HTML・CSS・JavaScriptは各パターンだけで動作する一式にする

### BUILD NOTES

HOMEの `[data-build-notes-count]` はビルド時に[記事生成処理](../scripts/content/render-note-pages.mjs)が更新する。CODING NOTE一覧（`build-notes/coding-note/index.html`）の `a.coding-note-card` 数に、今回生成するNOTE to SELFの記事数を加える。BUILD NOTESに抜粋する先頭2件やディレクトリ内のファイル数は使わない。

`npm run build` と `npm run build:fixture` はテストデータ、`npm run build:cms` はmicroCMSから取得した記事を使うため、合計は異なり得る。たとえば一覧5件とfixture 3件なら `08 NOTES`。公開件数をローカルの値で固定しない。[生成結果の検証](../scripts/check-note-build.mjs)で合計を照合する。

- 一覧はCODING NOTE、NOTE to SELFの順に表示する
- CODING NOTEはGit上の静的ページとして追加する
- NOTE to SELFはmicroCMSから一覧と詳細ページを生成する
- 記事本文のテーブルは小さい画面で要素内横スクロールを許可する
- 参照リンクは記事データに存在する場合だけ表示する

#### CODING NOTE詳細

- `build-notes/coding-note/coding-note-mark-bench.html`を詳細ページの参照実装とする
- 記事詳細のH1、BUILD NOTESとCODING NOTE一覧の記事カードのH3には`article-title`クラスを付ける。行間は通常`1.2`、画面幅640px以下では`1.3`とする。「】」と後続のタイトルが同じ行に並ぶ場合は間に余白を設け、狭い画面では横にはみ出さず折り返せるようにする
- パンくずの現在ページ名は記事のH1と同じ表記とし、狭い画面でも折り返して全文を表示する
- 記事のリード文・本文・リスト・表内の説明は、原則として句点「。」で文を区切り、同じ段落・項目内に次の文が続く場合は`<br />`で表示上も改行する。段落・項目の末尾には不要な改行を追加しない。タイトル、メタ情報、コード内の文字列は対象外とする
- 基本構成は、制作概要、目的と要件、担当範囲、サイト構成、技術構成、主要実装、レスポンシブとアクセシビリティ、課題と解決、検証と公開、関連リンクの順とする
- ヘッダーの制作情報は`.article-project-meta`を使い、TYPE、ROLE、STACK、STATUSを掲載内容に合わせて設定する
- 「課題と解決」は`.article-process-flow`を使い、課題、原因、解決、結果を4段階のフローとして順番に表示する。結果は最後の段階へ統合し、同内容のコールアウトを重複表示しない
- ポートフォリオ、完成サイト、Figma、ソースコードなどのCTAは`.article-project-links`へ配置し、存在するリンクだけを表示する
- 関連リンクの矢印は、サイト内リンクに「→」、外部リンクに「↗」を使う

#### CODING NOTEの作成・公開手順

原稿の表現と根拠は[記事編集ガイド](EDITORIAL-GUIDE.md)で確認する。

1. **制作情報を1か所に記録する。** 新規制作物は制作目的、要件、担当範囲を先に記入し、実装の判断や検証結果は作業中に追記する。掲載済みの制作物は、ポートフォリオを概要の下書きに使い、担当範囲や実装の詳細はソース・デモ・制作メモで補う。
2. **同じ制作情報から掲載先ごとの原稿を作る。** SO-Portfolioは「何を作ったか、なぜ作ったか、自分は何をしたか」を短く伝え、「制作・実装の詳細を見る」からCODING NOTEへ案内する。CODING NOTEには、要件、採用した実装と理由、課題への対応、検証結果、学んだことを記録する。完成サイトは実際の表示や操作を確認する先とする。
3. **記事とリンクを用意する。** 共通テンプレートでCODING NOTEの詳細ページを作り、タイトル・ファイル名・記事の公開日を確定する。SO-PortfolioからはCODING NOTEの詳細ページへ直接リンクし、CODING NOTEの関連リンクからは公開済みのポートフォリオ掲載ページと完成デモへ案内する。片方が先に公開される場合は、もう片方が閲覧可能になった時点でリンクを追加する。
4. **公開前に表示と根拠を確認する。** 記事見出し・パンくず・一覧のタイトルと、記事・一覧の公開日を照合する。記事詳細と両一覧の記事タイトルは、PCとスマートフォンの画面幅で行間、「】」の後の余白、折り返しを確認する。CODING NOTE一覧を記事の公開日が新しい順に並べ、同日は既存の順序を保つ。BUILD NOTESのCODING NOTE欄を一覧の先頭2件に揃え、表示件数と一覧へ戻る導線を確認する。関連リンクは、リンク先と矢印が共通ルールに合っているか確認する。技術的な説明はソースや検証結果と照合し、未確認の内容は確認項目として残す。

次のテンプレートを制作物ごとにコピーして使う。着手時は「基本情報」「制作概要」「目的と要件」「担当範囲」を優先し、ほかの欄は決まった時点で追記する。箇条書きと根拠の所在があれば原稿作成を始められる。空欄には必要に応じて「未確認」「未公開」「該当なし」を記入する。

```text
基本情報
- 制作物名／種別（TYPE）／担当の要約（ROLE）／使用技術（STACK）／公開状況（STATUS）：
- 記事タイトル案・ファイル名案・記事の公開予定日：
- 確認できる資料（リポジトリ、対象ファイル、デザイン、検証メモなど）：

01 制作概要：誰に向けて、何を作ったか。一文で。
02 目的と要件：制作・学習の目的、必要な機能、素材や制作上の制約。
03 担当範囲：自分が決めた・作業した・確認したこと。提供された素材やAIの支援を受けた工程。
04 サイト・ページ構成：ページや主要セクションとそれぞれの役割。
05 技術構成とファイル設計：使った技術、主要ファイルやデータの役割、確認できるソース。
06 主要な実装ポイント：取り上げる実装、その理由、確認できるコードや画面。
07 レスポンシブとアクセシビリティ：画面幅別の違い、操作・表示への配慮、確認状況。
08 課題と解決：課題 → 原因 → 解決 → 結果。結果を確認できる資料や条件。
09 検証と公開：端末・ブラウザー・操作条件、確認結果と未確認項目、公開方法。
10 関連リンク：SO-Portfolio、公開デモ、デザイン、ソース、教材のURLと公開可否。閲覧条件があれば案内方法。
```

原稿は制作と学習の記録としてまとめる。AI支援があった場合は担当範囲など、作業の分担が伝わる箇所で説明する。検証では、実装上の意図、実際に確認した結果、今後確認する項目を区別する。

## 6. ローカル起動

推奨環境はNode.js 22.12以上です。

```bash
npm ci
npm run dev
```

表示先は`http://localhost:4173/`です。終了は実行中のターミナルで`Ctrl+C`を使用します。別ポートを使う場合は`PORT`環境変数で指定します。

## 7. 検証

基本の検証は次の順で実行します。

```bash
npm run check
npm run check:detail
npm run build
```

用途別の主なコマンドは次のとおりです。

| コマンド | 対象 |
| --- | --- |
| `npm run check` | HTMLとローカル参照 |
| `npm run check:seo` | head、canonical、OGP、favicon、構造化データ |
| `npm run check:detail` | TOOLS詳細ページの構成 |
| `npm run check:content` | microCMS記事データ |
| `npm run check:sanitize` | CMS本文のサニタイズ |
| `npm run check:secrets` | 公開成果物への秘密情報混入 |
| `npm run check:note-build` | NOTE to SELFのFixture生成 |
| `npm run check:parts-count` | HOMEのWEB PARTSカテゴリ件数の自動生成・一覧との整合性 |

ツール固有処理を変更した場合は、`package.json`に定義された対応する`check:*`も実行します。

### 追加・改修時の確認事項

- **TOOLS** — 一覧カードと詳細、日付、操作・エラー表示、対応する個別テストを確認し、HOMEの件数を `npm run check:tools-count` で検証する。
- **WEB PARTS** — CATEGORYとカードの順序、パターン総数、デモ操作と掲載コード単体の再現性、キーボード・狭い画面・動きの抑制を確認する。件数は `npm run check:parts-count` で検証する。

## 8. 静的ビルド

通常のローカル確認ではFixture記事を使う静的ビルドを実行します。

```bash
npm run build
```

`npm run build`は`npm run build:fixture`と同じ処理です。生成先は`dist/`で、既存の静的ファイルとFixtureから生成したNOTE to SELFを配置します。

microCMSの実データを明示的に使う場合は次を実行します。

```bash
MICROCMS_SERVICE_DOMAIN=your-service-id \
MICROCMS_API_KEY=your-get-only-api-key \
npm run build:cms
```

ローカル確認用の値をGit管理ファイルへ保存しないでください。

## 9. microCMS

- APIエンドポイント：`blog`
- 管理対象：`NOTE to SELF`のみ
- APIキー：GET専用
- GitHub Actions Variable：`MICROCMS_SERVICE_DOMAIN`
- GitHub Actions Secret：`MICROCMS_API_KEY`
- Webhook：GitHub Actionsの`repository_dispatch`
- イベント名：`microcms_blog_update`

スキーマ、入力ルール、Fixture、生成先の詳細は[`microcms/README.md`](../microcms/README.md)を参照してください。導入時の検討履歴は[`MICROCMS-INTEGRATION-MEMO.md`](../MICROCMS-INTEGRATION-MEMO.md)に残します。

## 10. GitHub Actions・GitHub Pages

- `Validate`：pull request、`main`へのpush、手動実行で検証する
- `Deploy GitHub Pages`：`main`へのpush、手動実行、microCMS Webhookで静的生成して公開する
- 公開元はGitHub Actionsを使用する
- APIキーなどの機密値はRepository Secretsに保存する
- microCMS Webhook用のGitHubトークンは対象リポジトリだけに限定し、必要最小限の権限を付与する

`main`へpushした後は、両ワークフローの成功と公開URLの表示を確認します。

## 11. Head・SEO・公開URL

共通設定は`site.config.mjs`で管理します。HTMLの追加やタイトル、description、公開URL、favicon、OG画像の変更時は次を実行します。

```bash
npm run sync:head
npm run check:seo
```

主な方針は次のとおりです。

- 公開URLは`siteConfig.baseUrl`を正本とする
- 各ページへ一意の`title`とdescriptionを付ける
- canonical、Open Graph、Twitter Card、favicon、テーマカラーを全ページで整合させる
- 記事詳細ではArticle構造化データを生成する
- `test-`で始まる検証ページはnoindexとする
- 生成済みHTMLを手編集せず、設定・テンプレート・生成元を修正する

## 12. Git運用

コミットとプッシュはそれぞれ明示的な依頼に基づいて行います。変更前後で差分を確認し、目的に関係するファイルだけをステージングします。

```bash
git status --short
git diff
git add <変更したファイル>
git diff --cached
git commit -m "type: concise summary"
git push
```

コミット例：

- `docs: update public project documentation`
- `fix: improve article table contrast`
- `feat: add a new web tool`

毎回同じ`Add initial website`を使わず、変更内容が分かるメッセージにします。

## 13. ドキュメントの役割

| ファイル | 役割 |
| --- | --- |
| [AGENTS.md](../AGENTS.md) | Codex共通作業ルール |
| [ROADMAP.md](ROADMAP.md) | 移行計画・未完了事項 |
| [EDITORIAL-GUIDE.md](EDITORIAL-GUIDE.md) | 記事の表現・根拠と推敲方針 |
| `README.md` | 公開向けの短い概要 |
| `docs/SITE-SPEC.md` | 現行仕様と開発・公開手順の正本 |
| `PROJECT-HANDOFF.md` | 新しいチャット・作業環境向けの再開手順 |
| `microcms/README.md` | microCMSスキーマと記事運用 |
| `MICROCMS-INTEGRATION-MEMO.md` | microCMS導入時の設計判断・検討履歴 |
| `docs/github-pages-migration-audit.md` | 旧Git履歴と公開移行の監査記録 |

仕様変更時はまずこの文書を更新し、READMEや引き継ぎ文書へ同じ詳細を重複させない方針とします。
