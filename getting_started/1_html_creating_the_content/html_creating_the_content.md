# [HTML: コンテンツの作成](https://developer.mozilla.org/ja/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content)

- HTML
  - HyperText Markup Language
  - ウェブサイトのコンテンツの構造を作るために使うコード

## HTML とは

- HTML
  - コンテンツの構造を定義するマークアップ言語
- [要素](https://developer.mozilla.org/ja/docs/Glossary/Element)
  - HTML の構成要素
- [タグ](https://developer.mozilla.org/ja/docs/Glossary/Tag)
  - 要素の作成に使用されるもの

```html
<p>My cat is very grumpy</p>
```


### HTML 要素の中身

- 要素の構成用
  - 開始タグ
  - コンテンツ
  - 終了タグ
- 属性
  - 要素に付与できる追加情報

```html
<p class="editor-note">My cat is very grumpy</p>
```

### 要素の入れ子

- ネスト
  - 要素の中に他の要素を入れること

```html
<p>My cat is <strong>very</strong> grumpy.</p>
```

### 空要素

- [空要素](https://developer.mozilla.org/ja/docs/Glossary/Void_element)
  - コンテンツを持たない要素

```html
<img src="images/firefox-icon.png" alt="My test image" />
```

- 上記の `img` の例
  - 終了タグ `</img>` がない
  - 内部にコンテンツを持たない
- 画像要素
  - その機能を果たすためにコンテンツを囲むものではない
  - 目的は、画像を HTML ページの表示させたいところに埋め込むこと

## 初めての HTML 文書の作成

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>テストページ</title>
  </head>
  <body>
    <img src="" alt="テスト画像" />
  </body>
</html>
```

- `<!doctype html>`
  - 文書型宣言
  - 必須の前置き
  - 最近ではあまり機能しておらず、文書が正しく動作するために必要なだけとなっている
- `<html></html>`
  - `<html>` 要素
  - ルート要素と呼ばれることもある
    - ページのすべてのコンテンツを囲むもの
  - `lang` 属性
    - 文書の主要な言語の設定
- `<head></head>`
  - `<head>` 要素
  - ページの閲覧者に向けて表示するためのコンテンツではない、HTML ページに含めたいものをすべて収めるための入れ物
  - 検索エンジン向けのキーワード、ページのディスクリプション（説明書き）、ページの見た目を変更するための CSS、文字コードの宣言などを含む
- ...
- TODO: 追加でまとめる

## 画像

TODO: 追加でまとめる

## テキストのマークアップ

### 見出し

```html
<!-- 4 段階の見出し -->
<h1>メインタイトル</h1>
<h2>最上位の見出し</h2>
<h3>小見出し</h3>
<h4>孫見出し</h4>
```

### 段落

```html
<p>これは単一の段落です</p>
```

### リスト

TODO: 追加でまとめる

```html
<p>At Mozilla, we're a global community of</p>

<ul>
  <li>technologists</li>
  <li>thinkers</li>
  <li>builders</li>
</ul>

<p>working together…</p>
```

### リンク

```html
<a href="https://www.mozilla.org/en-US/about/manifesto/">
  Mozilla Manifesto
</a>
```
