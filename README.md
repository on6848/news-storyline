# news-storyline

ニュースの Storyline 可視化で、セッションの定義によって「失われる共起」と「合流・分岐」がどう変わるかを比較した研究のスライドである。

**公開ページとリンク**

<!-- readme-links:start -->
- スライド：[セッションの定義の比較（18ページ）](https://on6848.github.io/news-storyline/)
<!-- readme-links:end -->

![3つのセッションの定義](img/definitions.png)

## 手法

記事と線（人物・組織）を固定し、セッションの定義のみを変えて比較する。

```mermaid
flowchart TD
  A["記事の収集<br>GDELT"] --> B["記事の絞り込み<br>題材・地域・重複"]
  B --> C["線の抽出<br>人物・組織"]
  C --> D1["記事の定義"]
  C --> D2["分野の定義"]
  C --> D3["共起の定義"]
  D1 --> E["指標の計算<br>共起・合流・分岐"]
  D2 --> E
  D3 --> E
```

## 結果

2026年6〜8月の米国テキサス州の記事353件では、同じ記事に現れ続けた組が、定義によって分岐・合流・変化なしに分かれた。題材は1つ、期間は3か月であり、別の題材での再現性は未確認である。

![同じ記事を3つの定義で描いた Storyline](img/result.png)

## 操作

←→キーでページを移動し、F キーで全画面にする。

## データの出典

[The GDELT Project](https://www.gdeltproject.org/)。記事の見出し・要約・本文は、このリポジトリに含めていない。フォントは Noto Sans JP（`vendor/noto-sans-jp/LICENSE`）である。
