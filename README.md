# sinumy-corp-temp

corp.sinumy.com の仮ページ（ConoHa WING の停止中の簡易表示）。
1 枚もののページで、ヒーロー・Technology（事業内容）・活用シーンと製品・Company（会社概要）・Recruit（採用）・Contact（お問い合わせ）を並べる。

- 公開：GitHub Pages（main ブランチの直下）、カスタムドメイン corp.sinumy.com
- DNS：Sinumy の AWS Route 53 で corp.sinumy.com の A レコードを GitHub Pages の 4 つに向ける。MX・TXT は変えない。
- 戻すとき：A レコードを 157.120.209.94 に戻す。

## 中身の出どころ

- 文言・数字・画像は、2026-12-19 に見た本物の corp.sinumy.com（WordPress、テーマ sinumy2026）のトップ・会社概要・採用から写した。創作した文はない。
  - 仮ページのために足したのは、フォーム停止の案内（フッターの注記・Contact の冒頭・採用欄の 1 行）だけ。
  - 元の文のうち、フォームが無いと成り立たない「担当者より順次ご連絡いたします。」は外し、「募集職種は以下からご確認ください。」は「募集職種は採用情報でご確認ください。」にした。
- 画像は `assets/img/` に置き、外部の画像には直リンクしない。ヒーローの 2 枚は PNG を WebP に変えて軽くした。
  - ロゴ・イラスト・ヒーロー画像：Sinumy のサイトのテーマ画像
  - Investors・Awards のロゴ：同じくテーマ画像（各社・各団体の商標）
- SNS は元サイトの今の版に載っている note だけを載せる。X・Facebook は 2026-07〜08 の版（Wayback）にしかなく、今も使っているか確かめていないので載せていない。

## 元サイトの下層ページの URL

- `/company/`・`/recruit/`・`/contact/`・`/technology/`・`/case-study/` には、このページの該当する欄へ送るだけの `index.html` を置いた（HTTP 200 で返る）。
- それ以外の URL（ニュース・ブログの記事など）は `404.html` がトップへ送る。上の 5 つの下の階層（`/recruit/xxx/` など）も該当する欄へ送る。

## デザインとライセンス

- テンプレートは使わず、元サイトの配色（#266eb7・#18346f・#3c4248・#edf3f8）と構成をもとに手で書いた 1 ファイルの HTML/CSS。
- フォント：Noto Sans JP・Roboto を Google Fonts から読む（どちらも SIL Open Font License 1.1）。

## 確認待ち

- 資本金「1億500万円（資本準備金含む）」は元サイトの表記のまま。いまの額で正しいかは倉内さんに確認する。
