# Phase 1: Web基礎

> **ゴール：HTML/CSSで「自分でWebページを作れる」ようになる**
> **期間目安：4〜6週間（週数時間ペース）**

---

## 目次

1. [Webの仕組み](#1-webの仕組み)
2. [HTML](#2-html)
3. [CSS](#3-css)
4. [開発者ツール（DevTools）](#4-開発者ツールdevtools)
5. [AI活用：エラー解決と概念理解のサポート](#5--ai活用エラー解決と概念理解のサポート)
6. [演習問題](#6-演習問題)
7. [理解度チェックリスト](#7-理解度チェックリスト)

---

## 1. Webの仕組み

### 1.1 クライアントとサーバー

> **雑学ポイント：** 世界初のWebサーバーは、CERNにあったNeXTというコンピュータ。Tim Berners-Leeはそのマシンに「This machine is a server. DO NOT POWER IT DOWN!!（このマシンはサーバーです。絶対に電源を切らないで!!）」と手書きのメモを貼っていた。

Webサイトを見る時、裏側ではこういうやり取りが起きている。

```
あなたのPC（クライアント）  ──リクエスト──→  Webサーバー
                           ←──レスポンス──
```

- **クライアント**：Webサイトを「見る側」。ブラウザのこと。
- **サーバー**：Webサイトのデータを「提供する側」。インターネット上のどこかにあるPCのようなもの。

たとえば `https://www.google.com` にアクセスすると：

1. ブラウザ（クライアント）が「Googleのページをください」とリクエストを送る
2. Googleのサーバーが「はいどうぞ」とHTML/CSS/JavaScriptを返す（レスポンス）
3. ブラウザがそれを読み取って画面に表示する

レストランで例えると、あなた（クライアント）が注文（リクエスト）して、キッチン（サーバー）が料理（レスポンス）を出す、という流れ。

### 1.2 HTTPリクエスト/レスポンス

この「リクエストとレスポンスのやり取り」のルールを **HTTP**（HyperText Transfer Protocol）と呼ぶ。

今の段階では「WebはHTTPというルールに従ってデータをやり取りしている」とだけ覚えておけばOK。Phase 5で詳しくやる。

### 1.3 HTML / CSS / JavaScriptの役割

Webページは基本的にこの3つでできている。

| 技術 | 役割 | 例えると |
|------|------|---------|
| HTML | ページの「構造」と「内容」 | 骨格・骨組み |
| CSS | ページの「見た目」 | 服・化粧・インテリア |
| JavaScript | ページの「動き」 | 筋肉・動作 |

このPhaseではHTMLとCSSだけやる。JavaScriptはPhase 3で。

---

## 2. HTML

### 2.1 HTMLとは？

**HTML**（HyperText Markup Language）は、Webページの「構造」を書くための言語。「ここは見出し」「ここは段落」「ここはリンク」みたいに、ページの内容に意味づけをしていく。

> **雑学ポイント：** HTMLはTim Berners-Leeが1991年に考案した。世界初のWebサイト（info.cern.ch）は今でもアクセスできる。当時のHTMLにはタグが18個しかなかった。現在のHTML5には100個以上のタグがある。

### 2.2 タグの基本

HTMLは **タグ** で内容を囲んで書く。

```html
<p>これは段落です</p>
```

- `<p>` が**開始タグ**
- `</p>` が**終了タグ**（スラッシュがつく）
- 挟まれた部分が**コンテンツ**（内容）

この「タグで囲む」のがHTMLの全て。タグの種類を覚えれば書ける。

### 2.3 HTMLの基本構造

すべてのHTMLファイルは、こういう構造になっている。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ページのタイトル</title>
</head>
<body>
  <!-- ここに表示したい内容を書く -->
  <h1>見出し</h1>
  <p>段落のテキスト</p>
</body>
</html>
```

| 部分 | 役割 |
|------|------|
| `<!DOCTYPE html>` | 「これはHTML5ですよ」という宣言。おまじない。 |
| `<html lang="ja">` | HTML全体を囲む一番外側のタグ。`lang="ja"` は「このページは日本語」という情報 |
| `<meta charset="UTF-8">` | 文字コードの指定。これがないと日本語が文字化け（意味不明な記号に化ける）することがある |
| `<meta name="viewport" ...>` | スマホでの表示を正しくするための設定。これがないとスマホで見た時にページが極小表示になる |
| `<head>` | ページの設定情報。画面には表示されない裏方 |
| `<body>` | 実際に画面に表示される内容。主戦場 |
| `<!-- -->` | コメント。メモ書き用。画面には表示されない |

### 2.4 よく使うタグ

全部一気に覚える必要はない。使いながら覚えていけばいい。

**テキスト系**

```html
<h1>大見出し</h1>
<h2>中見出し</h2>
<h3>小見出し</h3>
<p>段落。文章のかたまり。</p>
<span>文中の一部分を囲みたい時に使う</span>
<strong>太字（重要な意味を持つ）</strong>
<br>  <!-- 改行。終了タグ不要 -->
```

**リンク・画像**

```html
<a href="https://www.google.com">Googleへ移動</a>
<img src="photo.png" alt="写真の説明">  <!-- 終了タグ不要 -->
```

- `href` や `src` はタグの追加情報で **属性（attribute）** と呼ぶ
- `alt` は画像が表示できない時の代替テキスト。目の不自由な方が使う読み上げソフトもこのテキストを読むので、書く癖をつけよう

**リスト**

```html
<!-- 箇条書き（順番なし） -->
<ul>
  <li>りんご</li>
  <li>バナナ</li>
  <li>みかん</li>
</ul>

<!-- 番号付きリスト -->
<ol>
  <li>手を洗う</li>
  <li>米を研ぐ</li>
  <li>炊飯器にセット</li>
</ol>
```

**グループ分け**

```html
<div>
  <!-- divは汎用の箱。レイアウトのためにグループ分けする時に使う -->
  <h2>セクション1</h2>
  <p>内容...</p>
</div>
```

`<div>` は「意味は特にないけど、まとめたい時に使う箱」。CSSでレイアウトを組む時にめちゃくちゃ使う。

**フォーム**

```html
<form>
  <label for="name">名前：</label>
  <input type="text" id="name" placeholder="山田太郎">

  <label for="email">メール：</label>
  <input type="email" id="email" placeholder="example@mail.com">

  <textarea placeholder="自由にコメントをどうぞ"></textarea>

  <button type="submit">送信</button>
</form>
```

| タグ | 役割 |
|------|------|
| `<form>` | フォーム全体を囲む |
| `<input>` | 1行の入力欄。`type`で種類が変わる（text, email, password, numberなど） |
| `<textarea>` | 複数行の入力欄 |
| `<button>` | ボタン |
| `<label>` | 入力欄の説明。`for`でどのinputに対応するか紐づける |
| `<select>` + `<option>` | ドロップダウン（プルダウン）メニュー |

**セレクトボックス（ドロップダウン）**

```html
<label for="color">好きな色：</label>
<select id="color">
  <option value="red">赤</option>
  <option value="blue">青</option>
  <option value="green">緑</option>
</select>
```

`<select>` でプルダウンメニューの枠を作り、`<option>` で選択肢を並べる。演習3で使うので覚えておこう。

**テーブル（表）**

```html
<table>
  <thead>
    <tr>
      <th>名前</th>
      <th>年齢</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>田中</td>
      <td>25</td>
    </tr>
    <tr>
      <td>佐藤</td>
      <td>30</td>
    </tr>
  </tbody>
</table>
```

`<tr>` = table row（行）、`<th>` = table header（見出しセル）、`<td>` = table data（データセル）。

---

## 3. CSS

### 3.1 CSSとは？

**CSS**（Cascading Style Sheets）は、HTMLで作った構造に「見た目」をつける言語。文字の色、大きさ、配置、余白……画面上のビジュアルに関することはすべてCSSの担当。

> **雑学ポイント：** CSSが登場する前は、HTMLの `<font>` タグで文字の色やサイズを指定していた。ページ内の全ての文字に個別にタグをつけていたので、デザイン変更は地獄だった。CSSの「C」は「Cascading（滝のように流れ落ちる）」の意味で、スタイルが親要素から子要素へ流れるように適用される仕組みを表している。

### 3.2 CSSの書き方

CSSの基本構文はこれ。

```css
セレクタ {
  プロパティ: 値;
}
```

```css
/* 例：pタグの文字色を赤にする */
p {
  color: red;
}

/* 例：h1タグの文字サイズを大きくして中央寄せ */
h1 {
  font-size: 32px;
  text-align: center;
}
```

- **セレクタ**：「どの要素に」スタイルを当てるか
- **プロパティ**：「何を」変えるか
- **値**：「どう」変えるか

### 3.3 CSSの適用方法

HTMLにCSSを適用する方法は主に3つある（HTMLタグに直接書く方法、`<style>` タグで `<head>` 内に書く方法、外部ファイルに分ける方法）。基本は **外部ファイル** を使う。CSSだけ別ファイルにすることで、HTML（構造）とCSS（見た目）を整理して管理できる。

```html
<!-- headタグの中に書く -->
<link rel="stylesheet" href="style.css">
```

HTMLファイルと同じフォルダに `style.css` を作って、そこにCSSを書く。これが標準的なやり方。

### 3.4 セレクタの種類

「どの要素にスタイルを当てるか」を指定する方法がいくつかある。

```css
/* タグ名で指定 */
p {
  color: blue;
}

/* class名で指定（.をつける） */
.highlight {
  background-color: yellow;
}

/* id名で指定（#をつける） */
#main-title {
  font-size: 40px;
}
```

```html
<!-- HTML側 -->
<p>普通の段落（青くなる）</p>
<p class="highlight">ハイライトされた段落（黄色背景）</p>
<h1 id="main-title">メインタイトル（40px）</h1>
```

- **classセレクタ**（`.クラス名`）：同じスタイルを複数の要素に使い回す時。一番よく使う
- **idセレクタ**（`#id名`）：ページ内で1つだけの要素に使う。idは同じページ内で重複できないルールなので、スタイルの使い回しには向かない。基本はclassを使おう

### 3.5 ボックスモデル

CSSを理解する上で**最重要の概念**。すべてのHTML要素は「箱（ボックス）」として扱われる。

```
┌──────────── margin（外側の余白）────────────┐
│  ┌──────── border（枠線）────────┐           │
│  │  ┌──── padding（内側の余白）────┐  │      │
│  │  │                              │  │      │
│  │  │     content（内容）           │  │      │
│  │  │                              │  │      │
│  │  └──────────────────────────────┘  │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

```css
.box {
  width: 200px;          /* 内容の幅 */
  padding: 20px;         /* 内側の余白 */
  border: 1px solid black; /* 枠線 */
  margin: 10px;          /* 外側の余白 */
}
```

> **💡 つまずきポイント**
> 「paddingとmarginの違いがわからない」は定番中の定番。padding＝箱の中の緩衝材（プチプチ）、margin＝箱と箱の間の距離、と覚えるとイメージしやすい。DevToolsで実際にボックスを確認してみると「あ、これか」となる。

### 3.6 Flexbox

要素を横に並べたり、中央に配置したりする時の最強ツール。Phase 1で一番重要なCSS機能。

> **雑学ポイント：** Flexbox登場以前、「CSSで要素を縦方向に中央揃えにする方法」はWeb開発者の間で定番の苦労話だった。何十もの裏技的なハック（`margin: auto`、`line-height`トリック、`table-cell`など）が生み出され、「CSSで縦中央揃えする方法を知っていれば面接に受かる」というジョークまであった。

```css
.container {
  display: flex;           /* Flexboxを有効にする */
  justify-content: center; /* 横方向の配置 */
  align-items: center;     /* 縦方向の配置 */
  gap: 16px;               /* 子要素同士の隙間 */
}
```

```html
<div class="container">
  <div>アイテム1</div>
  <div>アイテム2</div>
  <div>アイテム3</div>
</div>
```

**justify-contentの主な値**

| 値 | 動作 |
|----|------|
| `flex-start` | 左寄せ（初期値） |
| `center` | 中央寄せ |
| `flex-end` | 右寄せ |
| `space-between` | 両端に寄せて均等配置 |
| `space-around` | 均等配置（左右にも余白あり） |

**align-itemsの主な値**

| 値 | 動作 |
|----|------|
| `stretch` | 親の高さに合わせて伸びる（初期値） |
| `center` | 縦方向の中央 |
| `flex-start` | 上寄せ |
| `flex-end` | 下寄せ |

**flex-direction**

```css
.container {
  display: flex;
  flex-direction: column; /* 縦方向に並べる */
}
```

デフォルトは `row`（横並び）。`column` にすると縦並びになる。

> Flexboxは「親要素に `display: flex` をつけると、子要素の並びを制御できる」のが基本。親につけるのがポイント。子要素に直接つけるものじゃない。

### 3.7 レスポンシブの基礎

画面サイズによって見た目を変える仕組み。スマホとPCで別のレイアウトにする時に使う。

```css
/* 画面幅が768px以下（タブレットやスマホ相当）の時に適用されるスタイル */
@media (max-width: 768px) {
  .container {
    flex-direction: column; /* 横並び→縦並びに変更 */
  }
}
```

今の段階では「`@media`を使うと画面サイズに応じてスタイルを切り替えられる」ということだけ知っておけばOK。

### 3.8 よく使うCSSプロパティ

最初はこのあたりを覚えておけば大体なんとかなる。

| プロパティ | 役割 | 例 |
|-----------|------|-----|
| `color` | 文字色 | `color: #333;` |
| `background-color` | 背景色 | `background-color: #f0f0f0;` |
| `font-size` | 文字サイズ | `font-size: 16px;` |
| `font-weight` | 文字の太さ | `font-weight: bold;` |
| `text-align` | 文字の揃え方 | `text-align: center;` |
| `width` / `height` | 幅 / 高さ | `width: 100%;` |
| `margin` | 外側の余白 | `margin: 16px;` |
| `padding` | 内側の余白 | `padding: 8px 16px;` |
| `border` | 枠線 | `border: 1px solid #ccc;` |
| `border-radius` | 角の丸み | `border-radius: 8px;` |
| `display` | 表示方法 | `display: flex;` |
| `cursor` | マウスカーソルの形 | `cursor: pointer;` |

---

## 4. 開発者ツール（DevTools）

Phase 0で「存在だけ知っておく」と言ったDevTools。ここから本格的に使い始める。

> **雑学ポイント：** Chrome DevToolsの原型は「Firebug」というFirefoxの拡張機能。2006年に登場し、初めて「ブラウザ上でHTML/CSSをリアルタイム編集できる」体験を提供した。これがWeb開発を根本的に変え、やがて全てのブラウザが開発者ツールを標準搭載するようになった。

### 4.1 要素の検証

1. ブラウザでページを開く
2. 調べたい要素を**右クリック →「検証」**（または F12 → Elementsタブ）
3. HTMLの構造とCSSが表示される

これで「この要素にどんなCSSが当たっているか」がわかる。

### 4.2 CSSのその場編集

DevToolsのStyles（スタイル）パネルで、CSSの値を直接書き換えられる。**リアルタイムで画面に反映される**ので、「この値にしたらどうなるかな？」を即座に試せる。

ここでの変更は一時的なもので、ページをリロードすると元に戻る。壊す心配なし。

### 4.3 使い方の基本フロー

```
1. 見た目がおかしい要素を右クリック → 検証
2. StylesパネルでどのCSSが当たっているか確認
3. 値を変えてみて、期待通りの見た目になるか試す
4. うまくいったら、その値を自分のCSSファイルに反映する
```

> **💡 ポイント**
> 「CSSを書く → 保存 → ブラウザで確認」を繰り返すより、DevToolsで先に値を試してから書く方が圧倒的に速い。プロも普通にやっている。

### 4.4 コンソール

Elementsタブの隣にある **Console** タブ。ここにはエラーメッセージが表示される。赤い文字が出ていたら、何かがおかしいサイン。

今の段階ではHTMLやCSSのエラーが表示されることは少ないが、Phase 3（JavaScript）で死ぬほどお世話になる。存在を覚えておこう。

---

## 5. AI活用：エラー解決と概念理解のサポート

Phase 1でのAI活用レベルは、Phase 0と同じく「質問相手」。ただし、HTML/CSSを書き始めると「書いたけど思った通りにならない」が頻発する。このフラストレーションをAIで軽減する。

### 5.1 推奨する使い方

**概念がわからない時**
```
Flexboxのjustify-contentとalign-itemsの違いがわからない。
それぞれが「何方向」の配置を制御するのか、簡潔に教えてください。
```

**書いたけど動かない時**
```
以下のCSSで、カード要素を横3列に並べたいのに縦に並んでしまいます。
間違いがあれば指摘してください。

HTML:
<div class="card-list">
  <div class="card">カード1</div>
  <div class="card">カード2</div>
  <div class="card">カード3</div>
</div>

CSS:
.card {
  display: flex;
  width: 30%;
}
```

**サイトの構造を理解したい時**
```
よくあるWebサイトのヘッダー（ロゴが左、ナビゲーションが右）を
HTML/CSSで作る場合、どういうタグ構成になるか教えてください。
```

### 5.2 ルール

- CSSの見た目調整は、**まず自分でDevToolsを使って試す** → それでもわからない時にAIに聞く
- 「このレイアウトのHTML/CSS全部書いて」は **NG**。部分的に聞くのはOK
- AIに聞く時は **具体的なコードと「何が起きているか」を添える**（Phase 0で練習した「良い聞き方」の実践）

### 5.3 AIに聞く前にやること

```
1. DevToolsで要素を検証して、今どんなCSSが当たっているか確認する
2. 自分なりに原因を推測する（「paddingが大きすぎ？」「display: flexが足りない？」）
3. DevToolsで値を変えて試してみる
4. それでもわからなければ、試したことと一緒にAIに聞く
```

この手順を踏む癖をつけると、AIなしでも問題解決できる力が育つ。最初は面倒でも、後々めちゃくちゃ効いてくる。

---

## 6. 演習問題

### 演習1：自己紹介ページを作る

以下の要件で自己紹介ページを作ろう。

**要件：**
- ファイル：`profile.html` と `style.css`
- 自分の名前を `<h1>` で表示
- 趣味・好きなものなどを `<ul>` でリスト表示
- 「好きなWebサイト」への `<a>` リンクを1つ以上
- 背景色、文字色をCSSで変更
- 全体を中央寄せ

**ディレクトリ：**
```
web-study/phase1/exercise1/
├── profile.html
└── style.css
```

**フォルダとファイルの作り方：**
Phase 0で練習したように、VS Codeでフォルダを操作する。
1. VS Codeで `web-study` フォルダを開く（「ファイル」→「フォルダーを開く」）
2. 左サイドバーの `web-study` フォルダ名の横にあるフォルダアイコンをクリックして「phase1」フォルダを作る
3. 同じ方法で「phase1」の中に「exercise1」フォルダを作る
4. 「exercise1」フォルダの横にあるファイルアイコンをクリックして「profile.html」を作る
5. 同じ方法で「style.css」を作る

**確認ポイント：**
- ブラウザで `profile.html` を開いて表示を確認。`style.css` が読み込まれていなかったら `<link>` タグの `href` パスを見直す

---

### 演習2：カード一覧レイアウトの模写

以下のような「カードが横に3枚並んだレイアウト」を再現しよう。

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│  画像     │  │  画像     │  │  画像     │
│           │  │           │  │           │
│  タイトル  │  │  タイトル  │  │  タイトル  │
│  説明文   │  │  説明文   │  │  説明文   │
└──────────┘  └──────────┘  └──────────┘
```

**要件：**
- カード3枚を **Flexbox** で横並びにする
- 各カードに画像（`<img>`。画像URLは `https://via.placeholder.com/300x200` を使ってOK）、タイトル（`<h3>`）、説明文（`<p>`）
- カードに `border`、`border-radius`、`padding` をつけて「カードっぽく」する
- `gap` でカード同士の間隔をあける

**ヒント：**
- `display: flex` は**親要素**（カードを囲む `<div>`）につける
- 画像がはみ出したら `img { width: 100%; }` を試す

---

### 演習3：お問い合わせフォーム

以下の入力項目を持つフォームページを作ろう。

**要件：**
- 名前（テキスト入力）
- メールアドレス（email入力）
- お問い合わせ種別（セレクトボックスで「質問」「要望」「その他」から選択）
- メッセージ本文（テキストエリア）
- 送信ボタン

**追加CSS：**
- 各入力欄の幅を揃える
- ボタンに背景色とホバー時の色変化をつける（`:hover` 擬似クラス）
- フォーム全体を中央寄せ、最大幅600pxくらい

**ヒント：**

セレクトボックスはこう書く。
```html
<select id="category">
  <option value="question">質問</option>
  <option value="request">要望</option>
  <option value="other">その他</option>
</select>
```

ホバー時の色変化はこう書く。
```css
button {
  background-color: #3b82f6;
  color: white;
}

button:hover {
  background-color: #2563eb;
}
```

---

### 演習4：AIを使ったデバッグ練習

以下のHTML/CSSには意図的にバグが入っている。**まずDevToolsで原因を探り**、自力で直せなかったらAIに質問してみよう。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>バグ探し</title>
  <style>
    .container {
      display: flex;
      justify-content: center;
    }
    .box {
      width: 150px;
      height: 150px;
      background-color: #3b82f6;
      color: white;
      text-align: center;
      margin: 10px;
    }
    .box p {
      line-height: 150px;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="box"><p>Box 1<p></div>
    <div class="box"><p>Box 2</p></div>
    <div class="box"><p>Box 3</p></div>
  </div>
</body>
</html>
```

**やること：**
1. このHTMLをファイルに保存してブラウザで開く
2. 表示がおかしい箇所を見つける
3. DevToolsで要素を検証して原因を探る
4. 自力で修正を試みる
5. わからなければAIに「このHTMLの表示がおかしい。コードと起きている現象を伝えるので、問題点を指摘してください」と聞く

**ポイント：** AIに聞く前に「自分は何をやって、何がわかって、何がわからないか」を整理する癖をつける。

---

## 7. 理解度チェックリスト

### Webの仕組み

- [ ] クライアントとサーバーの役割を説明できる
- [ ] 「ブラウザでURLを入力してからページが表示されるまで」の流れをざっくり説明できる
- [ ] HTML / CSS / JavaScript それぞれの役割を説明できる

### HTML

- [ ] HTMLの基本構造（`<!DOCTYPE>`, `<html>`, `<head>`, `<body>`）を書ける
- [ ] 見出し（h1〜h3）、段落（p）、リンク（a）、画像（img）を使える
- [ ] リスト（ul/ol + li）を書ける
- [ ] フォーム（form, input, textarea, button, select）を書ける
- [ ] テーブル（table, tr, th, td）を書ける
- [ ] `<div>` でグループ分けする意味を理解している
- [ ] class と id の違いを説明できる

### CSS

- [ ] CSSの基本構文（セレクタ { プロパティ: 値; }）を書ける
- [ ] 外部CSSファイルをHTMLに読み込める
- [ ] タグセレクタ、classセレクタ、idセレクタを使い分けられる
- [ ] ボックスモデル（content, padding, border, margin）を説明できる
- [ ] `display: flex` で要素を横並びにできる
- [ ] `justify-content` と `align-items` の違いを説明できる
- [ ] `@media` でレスポンシブ対応ができることを知っている

### 開発者ツール

- [ ] 右クリック →「検証」で要素のHTML/CSSを確認できる
- [ ] DevToolsのStylesパネルでCSSの値をその場で変えて試せる
- [ ] Consoleタブの存在を知っている

### AI活用

- [ ] AIに質問する時、具体的なコードと状況を添えて聞ける
- [ ] AIに聞く前にDevToolsで自分で調べることができる
- [ ] 「全部書いて」ではなく、部分的にAIに質問できる

---

## 次のステップ

チェックリストが全部埋まったら、**Phase 2: 開発環境構築** に進もう。

HTMLとCSSは「書いて → 確認して → 直して」の繰り返しで上達する。完璧に覚える必要はない。「あのタグなんだっけ？」と思ったらすぐ調べればいい。調べる回数が減っていくのが上達の証。
