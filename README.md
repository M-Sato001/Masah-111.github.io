# Portfolio — 佐藤 誠大 / SATO MASAHIRO

ネットワーク分野の研究職を志す学生のポートフォリオサイト。
単一の HTML ファイルで作り、日本語と英語を切り替えられる。

**公開先**: https://m-sato001.github.io/Masah-111.github.io/

*A single-file portfolio site with Japanese/English switching, built by a student
aiming for a research career in networking.*

## 構成

- `index.html` … サイト本体（HTML / CSS / JavaScript を 1 ファイルに収めている）
  - 日本語 ⇄ 英語の切り替え（`data-i18n` 属性 + 辞書、選択は `localStorage` に保存）
  - レスポンシブ対応（モバイルではハンバーガーメニュー）
  - スクロールに応じた表示アニメーション（`IntersectionObserver`）
- 外部ライブラリ・ビルド工程なし。ブラウザで `index.html` を開けばそのまま動く。

## 掲載している制作物

| 制作物 | 内容 |
|---|---|
| [tiny-httpd](https://github.com/M-Sato001/tiny-httpd) | C 言語で TCP ソケットから自作した HTTP/1.1 サーバ |
| [AIQuiz](https://github.com/M-Sato001/AIQuiz-app) | PDF 教材から AI が問題を生成・採点する学習ツール |

## ライセンス

サイトのコードは MIT。掲載している文章と経歴は著者に帰属する。
