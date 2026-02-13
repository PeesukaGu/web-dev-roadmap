# Phase 3: JavaScript基礎

> **ゴール：ロジックを自分で書けるようになる**
> **期間目安：6〜8週間（週数時間ペース）**

---

## 目次

1. [JavaScriptとは](#1-javascriptとは)
2. [基本構文](#2-基本構文)
3. [配列とオブジェクト](#3-配列とオブジェクト)
4. [DOM操作](#4-dom操作)
5. [非同期処理](#5-非同期処理)
6. [fetch API](#6-fetch-api)
7. [ES Modules](#7-es-modules)
8. [エラー対処](#8-エラー対処)
9. [AI活用：デバッグパートナー + コードレビュー相手](#9--ai活用デバッグパートナー--コードレビュー相手)
10. [演習問題](#10-演習問題)
11. [理解度チェックリスト](#11-理解度チェックリスト)

---

> **⚠️ このPhaseが一番つまずく**
> ここまでの「HTMLタグを書く」「CSSで見た目を整える」とは質的に違う。「ロジック（論理）を組み立てる」能力が必要になる。最初はわけがわからなくて当然。何度も書いて動かして、少しずつ慣れていこう。

---

## 1. JavaScriptとは

HTMLが「構造」、CSSが「見た目」だったのに対して、JavaScriptは **「動き」** を担当する。

> **雑学ポイント：** JavaScriptは1995年にBrendan EichがNetscape社でたった10日間で作った言語。名前に「Java」が入っているが、Javaとは全く別の言語。当時Javaが大人気だったので、マーケティング目的で名前を借りた。この命名は「今世紀最大の混乱を招いた命名」と言われることもある。

- ボタンを押したら何か表示する
- 入力内容に応じて画面を変える
- サーバーからデータを取ってきて表示する

こういった「ユーザーの操作に応じて何かする」はすべてJavaScriptの仕事。

### 1.1 JavaScriptの実行方法

**方法1：HTMLファイルに埋め込む**
```html
<script>
  console.log("Hello, JavaScript!");
</script>
```

**方法2：外部ファイルを読み込む（推奨）**
```html
<!-- HTMLの</body>の直前に書く -->
<script src="script.js"></script>
```

`<script>` を `</body>` の直前に書くのは、HTMLの読み込みが先に終わってからJavaScriptを実行するため。先頭に書くと、HTMLの要素がまだ表示されていないのにJavaScriptが動いてエラーになることがある。

```javascript
// script.js
console.log("Hello, JavaScript!");
```

**方法3：DevToolsのConsoleで直接打つ**

F12 → Consoleタブを開いて、そこにJavaScriptを入力するとその場で実行できる。ちょっとした動作確認に便利。

### 1.2 console.log

JavaScriptの `console.log()` は「値をConsoleに表示する」命令。今後ずーーっと使うので、呼吸をするように使えるようにしよう。

```javascript
console.log("文字列を表示");
console.log(123);
console.log("計算結果:", 1 + 2);
```

DevToolsのConsoleタブに出力される。画面には出ない。

---

## 2. 基本構文

### 2.1 変数

データに名前をつけて保存する箱。

```javascript
let name = "田中";     // 後から変更できる変数
const age = 25;        // 後から変更できない変数（定数）
```

- **`let`**：値が後から変わる可能性があるもの
- **`const`**：一度決めたら変わらないもの

迷ったら `const` を使う。「後から変えたくなったら `let` に変える」くらいのスタンスでOK。

> `var` という古い書き方もあるが、今は使わない。見かけたら「古いコードだな」と思ってスルー。

### 2.2 データ型

JavaScriptで扱う値の種類。

```javascript
// 文字列（string）
const greeting = "こんにちは";

// 数値（number）
const score = 100;
const tax = 0.1;

// 真偽値（boolean）
const isActive = true;
const isClosed = false;

// null / undefined
const data = null;          // 「値がない」ことを意図的に表す
let something;              // 宣言したけど値を入れてない → undefined
```

### 2.3 条件分岐

「もし〇〇なら△△する」。プログラミングの超基本。

```javascript
const score = 80;

if (score >= 80) {
  console.log("合格！");
} else if (score >= 60) {
  console.log("もう少し！");
} else {
  console.log("不合格...");
}
```

**比較演算子**

| 演算子 | 意味 | 例 |
|--------|------|-----|
| `===` | 等しい | `score === 100` |
| `!==` | 等しくない | `score !== 0` |
| `>` | より大きい | `score > 60` |
| `>=` | 以上 | `score >= 60` |
| `<` | より小さい | `score < 30` |
| `<=` | 以下 | `score <= 100` |

> `==`（ゆるい比較）ではなく `===`（厳密な比較）を使う。理由は細かいが、`==` だと `"0" == 0` が `true` になるなど意図しない動作をすることがある。

### 2.4 ループ

同じ処理を繰り返す。

```javascript
// for文
// (初期値; 続ける条件; 毎回の変化) と読む
// i++ は「iを1増やす」の省略形（i = i + 1 と同じ）
for (let i = 0; i < 5; i++) {
  console.log(i); // 0, 1, 2, 3, 4
}

// 配列をループ（for...of）
const fruits = ["りんご", "バナナ", "みかん"];
for (const fruit of fruits) {
  console.log(fruit);
}
```

### 2.5 関数

処理をまとめて名前をつけたもの。「同じことを何度も書くのは面倒 → 関数にまとめる」。

```javascript
// 関数の定義
function greet(name) {
  return `こんにちは、${name}さん！`;
}

// 関数の呼び出し
console.log(greet("田中")); // こんにちは、田中さん！
console.log(greet("佐藤")); // こんにちは、佐藤さん！
```

- `name` の部分を **引数（ひきすう）** と呼ぶ。関数に渡すデータの「受け取り口」
- `greet("田中")` のように呼び出す時に渡す値（`"田中"`）のことも引数と呼ぶ
- `return` は関数の「戻り値（返す値）」を指定する。呼び出し元に結果を返す

**アロー関数（=>）**

関数の別の書き方。こっちの方がよく使う。

```javascript
const greet = (name) => {
  return `こんにちは、${name}さん！`;
};

// 処理が1つの式だけなら {} と return を省略できる
const greet = (name) => `こんにちは、${name}さん！`;
```

**テンプレートリテラル**

上の例で使った `` `こんにちは、${name}さん！` `` はテンプレートリテラル。バッククォート（`` ` ``）で囲むと、`${}` の中に変数や式を埋め込める。文字列の連結が楽になる。

```javascript
const name = "田中";
const age = 25;

// これは面倒
const text1 = name + "さんは" + age + "歳です";

// これが楽（テンプレートリテラル）
const text2 = `${name}さんは${age}歳です`;
```

---

## 3. 配列とオブジェクト

### 3.1 配列

複数の値をまとめて管理するリスト。

> **雑学ポイント：** プログラミングで配列のインデックスが「1」ではなく「0」から始まる理由は、C言語時代のメモリ管理に由来する。配列の先頭からの「オフセット（ずれ幅）」で位置を表すため、先頭要素のオフセットは0になる。この慣習は50年以上続いていて、今も多くの言語で踏襲されている。

```javascript
const fruits = ["りんご", "バナナ", "みかん"];

console.log(fruits[0]); // "りんご" ← インデックスは0から始まる
console.log(fruits.length); // 3

fruits.push("ぶどう");   // 末尾に追加
fruits.pop();            // 末尾を削除
```

### 3.2 配列の便利メソッド

ここが Phase 3 最初の山場。使いこなせるとJavaScriptが一気に楽しくなる。

**map：配列の各要素を変換して新しい配列を作る**
```javascript
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map((num) => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]
```

**filter：条件に合う要素だけを抽出する**
```javascript
const numbers = [1, 2, 3, 4, 5];
const even = numbers.filter((num) => num % 2 === 0);
console.log(even); // [2, 4]
```

**find：条件に合う最初の1つを見つける**
```javascript
const users = [
  { name: "田中", age: 25 },
  { name: "佐藤", age: 30 },
  { name: "鈴木", age: 20 },
];
const found = users.find((user) => user.name === "佐藤");
console.log(found); // { name: "佐藤", age: 30 }
```

**reduce：配列を1つの値にまとめる**
```javascript
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum); // 15
```

> `reduce` は最初わかりにくい。「左から順番に値を足し合わせていく」イメージ。すぐに理解できなくても、`map` と `filter` が使えれば当面は大丈夫。

### 3.3 スプレッド構文

`...` で配列やオブジェクトの中身を展開する。

```javascript
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]

const obj1 = { name: "田中", age: 25 };
const obj2 = { ...obj1, age: 26 }; // nameはそのまま、ageだけ更新
```

### 3.4 分割代入

配列やオブジェクトから値を取り出す便利な書き方。

```javascript
// オブジェクトの分割代入
const user = { name: "田中", age: 25, city: "東京" };
const { name, age } = user;
console.log(name); // "田中"
console.log(age);  // 25

// 配列の分割代入
const [first, second] = ["りんご", "バナナ", "みかん"];
console.log(first);  // "りんご"
console.log(second); // "バナナ"
```

### 3.5 オブジェクト

キーと値のペアでデータを管理する。いわば「名前つきの引き出し」。

```javascript
const user = {
  name: "田中",
  age: 25,
  hobbies: ["読書", "映画"],
  greet() {
    // this = この関数が属しているオブジェクト（ここでは user）を指す
    return `こんにちは、${this.name}です`;
  },
};

console.log(user.name);      // "田中"
console.log(user["age"]);    // 25（こういう書き方もある）
console.log(user.greet());   // "こんにちは、田中です"
```

---

## 4. DOM操作

### 4.1 DOMとは

**DOM**（Document Object Model）は、HTMLをJavaScriptから操作するための仕組み。HTMLの各要素をJavaScriptの「オブジェクト」として扱い、追加・変更・削除ができる。

### 4.2 要素の取得

```javascript
// IDで取得（1つだけ）
const title = document.getElementById("main-title");

// CSSセレクタで取得（1つだけ）
const button = document.querySelector(".submit-btn");

// CSSセレクタで全部取得（複数）
const items = document.querySelectorAll(".item");
```

`querySelector` はCSSのセレクタと同じ書き方で要素を指定できるので、こっちがよく使われる。

### 4.3 要素の変更

```javascript
const title = document.querySelector("#main-title");

// テキストの変更
title.textContent = "新しいタイトル";

// HTMLの変更
title.innerHTML = "<span>装飾付き</span>タイトル";

// スタイルの変更
title.style.color = "red";
title.style.fontSize = "24px";

// classの追加・削除
title.classList.add("highlight");
title.classList.remove("highlight");
title.classList.toggle("highlight"); // あれば外す、なければつける
```

### 4.4 イベントリスナー

「ボタンが押されたら」「入力が変わったら」のように、ユーザーの操作に反応させる仕組み。

```javascript
const button = document.querySelector("#my-button");

button.addEventListener("click", () => {
  console.log("ボタンが押された！");
});
```

よく使うイベント：

| イベント | タイミング |
|---------|-----------|
| `click` | クリックされた時 |
| `input` | 入力内容が変わった時 |
| `submit` | フォームが送信された時 |
| `keydown` | キーが押された時 |
| `change` | 値が確定した時（セレクトボックスなど） |

### 4.5 要素の追加・削除

```javascript
// 新しい要素を作成して追加
const newItem = document.createElement("li");
newItem.textContent = "新しいアイテム";
document.querySelector("#my-list").appendChild(newItem);

// 要素の削除
const target = document.querySelector("#target");
target.remove();
```

---

## 5. 非同期処理

### 5.1 なぜ非同期処理が必要か

> **雑学ポイント：** 非同期処理が難しすぎて、コールバック関数が何重にも入れ子になったコードは「コールバック地獄（Callback Hell）」と呼ばれ、専用の解説サイト（callbackhell.com）まで作られた。この地獄から救うために Promise が生まれ、さらに楽に書ける async/await が登場した。

JavaScriptは基本的に「上から下へ1行ずつ」実行される。でも、サーバーからデータを取ってくるような処理は時間がかかる。

「データが届くまで画面が完全にフリーズする」のは困る。だから「データを待ってる間も他のことを進める」仕組みが非同期処理。

レストランで例えると：
- **同期処理** = 1つの料理ができるまで次の注文を受けない → 大行列
- **非同期処理** = 料理を作ってる間に次の注文を受ける → 効率的

### 5.2 コールバック → Promise → async/await

非同期処理の書き方は歴史的に進化してきた。

**コールバック（古いやり方）**
```javascript
setTimeout(() => {
  console.log("2秒後に実行");
}, 2000);
```

**Promise**
```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("成功！");
  }, 2000);
});

promise
  .then((result) => console.log(result))   // "成功！"
  .catch((error) => console.log(error));
```

**async/await（今の主流。これを使う）**
```javascript
const fetchData = async () => {
  try {
    const result = await someAsyncFunction();
    console.log(result);
  } catch (error) {
    console.log("エラー:", error);
  }
};
```

> **💡 つまずきポイント**
> 非同期処理はPhase 3で一番難しいところ。最初は `async/await` の書き方をパターンとして覚えて、使っているうちに理解が追いつくスタイルでOK。完全に理解してから書こうとすると、いつまでも進めない。

---

## 6. fetch API

### 6.1 fetchとは

> **雑学ポイント：** JSON（JavaScript Object Notation）は、その生みの親であるDouglas Crockfordによると「発明したのではなく、発見した」もの。JavaScriptのオブジェクト記法がそのままデータ交換形式として使えることに気づいただけ、ということ。シンプルゆえに世界中で最も使われるデータ形式になった。

外部のサーバー（API）からデータを取得するための仕組み。Phase 5で自分でAPIを作るが、まずは他の人が公開しているAPIからデータを取ってくる練習をする。

### 6.2 基本的な使い方

```javascript
const fetchUsers = async () => {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
    const data = await response.json(); // サーバーから返ってきたJSON（テキスト形式）をJavaScriptのオブジェクトに変換する
    console.log(data);
  } catch (error) {
    console.log("データの取得に失敗:", error);
  }
};

fetchUsers();
```

> このURL（`https://jsonplaceholder.typicode.com/...`）は、練習用に無料で公開されているテスト用API。実際にアクセスするとJSONデータが返ってくる。

パターンとして覚えるべき流れ：
```
1. fetch(URL) でリクエストを送る
2. await でレスポンスを待つ
3. .json() でJSONデータをパースする
4. try/catch でエラーに備える
```

### 6.3 取得したデータを画面に表示する

```javascript
const displayUsers = async () => {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    const users = await response.json();

    const list = document.querySelector("#user-list");
    users.forEach((user) => {
      const li = document.createElement("li");
      li.textContent = `${user.name} (${user.email})`;
      list.appendChild(li);
    });
  } catch (error) {
    console.log("エラー:", error);
  }
};

displayUsers();
```

Phase 3で学んだ「DOM操作」と「fetch」が組み合わさると、**外部のデータを取ってきて画面に表示する** ということができる。これがWebアプリの基本中の基本。

---

## 7. ES Modules

### 7.1 import / export

コードが長くなってきたら、ファイルを分割して管理する。その時に使うのが `import` と `export`。

```javascript
// math.js（エクスポートする側）
export const add = (a, b) => a + b;
export const multiply = (a, b) => a * b;
```

```javascript
// main.js（インポートする側）
import { add, multiply } from "./math.js";

console.log(add(2, 3));      // 5
console.log(multiply(2, 3)); // 6
```

HTMLで使う時は `type="module"` をつける。これがないとブラウザが `import/export` を理解できない。
```html
<script type="module" src="main.js"></script>
```

今の段階では「ファイルを分けてimport/exportで繋げる」ことだけ覚えておけばOK。Phase 4のReactで当たり前のように使うことになる。

---

## 8. エラー対処

### 8.1 エラーメッセージの読み方

> **雑学ポイント：** 「バグ（bug）」という言葉の由来は、1947年にGrace Hopperがハーバード大学のMark IIコンピュータのリレーに挟まった本物の蛾（moth = 虫）を発見したことに遡る。当時のログに蛾をテープで貼り付けて「最初の本物のバグが見つかった（First actual case of bug being found）」と記録したノートは、現在もスミソニアン博物館に展示されている。

DevToolsのConsoleに赤い文字が出たら、それはエラーメッセージ。怖がらなくていい。むしろ「何が悪いか教えてくれている」ので、ありがたく読む。

**よくあるエラー**

| エラー | 意味 | よくある原因 |
|--------|------|-------------|
| `ReferenceError: x is not defined` | 変数 x が見つからない | 変数名のタイポ、宣言忘れ |
| `TypeError: Cannot read properties of null` | nullのプロパティにアクセスした | querySelectorで要素が見つかっていない |
| `SyntaxError: Unexpected token` | 文法エラー | カッコの閉じ忘れ、カンマ忘れ |
| `TypeError: x is not a function` | 関数じゃないものを関数として呼んだ | 変数名と関数名の重複 |

### 8.2 console.logデバッグ

バグの原因を探る一番シンプルな方法。怪しい場所に `console.log()` を仕込んで、値がどうなっているか確認する。

```javascript
const handleClick = () => {
  const input = document.querySelector("#todo-input");
  console.log("input要素:", input);          // 要素が取れてるか確認
  console.log("入力値:", input.value);        // 値が取れてるか確認

  const todos = getTodos();
  console.log("Todo一覧:", todos);            // データの中身を確認
};
```

地道だけど、これが一番確実。「ここまでは動いてる」「ここでおかしくなる」を切り分けていくのがデバッグの基本。

---

## 9. AI活用：デバッグパートナー + コードレビュー相手

Phase 3は一番つまずきが多いPhase。メンターが隣にいない時間にハマって進めなくなるのが一番もったいない。AIを「デバッグパートナー」として使って、詰まりを減らそう。

### 9.1 AIへの質問テンプレート（3点セット）

AIにコードの問題を聞く時は、以下の3点を必ず添える。

```
【やりたいこと】ボタンを押したらTodoリストに項目を追加したい
【書いたコード】
（ここにコードを貼る）
【起きている問題】ボタンを押しても画面に何も表示されない
```

余裕があれば4点目を追加。

```
【試したこと】console.logを入れたら、関数自体は呼ばれている。
addEventListenerは動いているが、appendChildの前で止まっている気がする。
```

「試したこと」を書けると、AIの回答精度がグンと上がる。自分のデバッグの過程を整理する訓練にもなる。

### 9.2 推奨する使い方

**エラーメッセージの解読**
```
以下のエラーが出ました。原因と対処法を教えてください。

TypeError: Cannot read properties of null (reading 'addEventListener')
  at script.js:15:10
```

**コードの問題点チェック**
```
以下のコードで問題点があれば指摘してください。
（コードを貼る）
```

**概念の比較**
```
JavaScriptのforEachとmapの違いを、具体的なコード例で教えてください。
それぞれどういう場面で使い分けるかも知りたいです。
```

### 9.3 やってはいけないこと

- **「Todoアプリ作って」のような丸投げは禁止**。自分で書く。行き詰まった部分だけ聞く。
- **AIが生成したコードは1行ずつ「何をしているか」を説明できること**。説明できないコードは使わない。
- **課題の完成品をAIに作らせない**。それは学習ではなくカンニング。
- **「なぜこう書いたの？」と聞かれた時に「AIがそう言ったから」と答えない**。AIを参考にしたとしても、採用した理由を自分の言葉で説明できなければ、理解したとは言えない。

### 9.4 AIにコードレビューを頼む

課題を完成させた後に、AIにレビューを依頼するのはとても効果的。

```
以下のTodoアプリのコードを書きました。
改善できる点があれば指摘してください。
特に以下の観点でお願いします：
- 変数名やコード構成でわかりにくい部分
- エラーハンドリングで不足している部分
- もっと簡潔に書ける部分

（コードを貼る）
```

AIの指摘を1つ以上反映するのを習慣にしよう。「自分では気づけなかった改善点」に出会えるのが、AIレビューの一番の価値。

---

## 10. 演習問題

### 演習1：Todoアプリ（DOM操作版）

HTMLとJavaScript（DOM操作）だけでTodoアプリを作ろう。フレームワークは使わない。

**要件：**
- テキスト入力欄と「追加」ボタンがある
- ボタンを押すと入力内容がリストに追加される
- 各Todo項目に「削除」ボタンがあり、押すとその項目が消える
- 入力欄が空の時にボタンを押しても追加されない

**ファイル構成：**
```
web-study/phase3/todo/
├── index.html
├── style.css
└── script.js
```

**ヒント：**
- `addEventListener("click", ...)` でボタンのクリックを検知
- `document.createElement("li")` で新しいリスト項目を作る
- `element.remove()` で要素を削除

---

### 演習2：外部APIからデータ取得

公開API（JSONPlaceholder）からユーザー一覧を取得して、画面に表示しよう。

**APIのURL：** `https://jsonplaceholder.typicode.com/users`

**要件：**
- ページ読み込み時にAPIからデータを取得
- ユーザーの名前、メールアドレス、住所（city）を一覧表示
- データ取得中に「読み込み中...」を表示
- エラー時に「データの取得に失敗しました」を表示

**ヒント：**
- `async/await` + `fetch` + `try/catch` のパターンで書く
- 一覧表示には `forEach` または `map` で要素を生成

---

### 演習3：簡易クイズアプリ

3問以上のクイズを出題して、正解数を表示するアプリ。

**要件：**
- クイズのデータは配列で管理する
- 1問ずつ表示して、選択肢をボタンで表示
- ボタンを押すと正解/不正解を表示して次の問題へ
- 全問終了後にスコアを表示

**データの例：**
```javascript
const quizzes = [
  {
    question: "HTMLは何の略？",
    options: ["Hyper Text Markup Language", "High Tech Modern Language", "Home Tool Markup Language"],
    answer: 0,
  },
  // ... 以下省略
];
```

---

### 演習4：AIコードレビュー

演習1〜3のいずれかの完成コードを、AIにレビューしてもらおう。

**手順：**
1. 完成したコードをAIに渡す
2. 「改善できる点を指摘してください」と依頼する
3. AIの指摘の中から、**最低1つ**を実際にコードに反映する
4. 「どこをどう直したか」「なぜその指摘を採用したか」をメモする

**ポイント：** AIの指摘が全部正しいとは限らない。「この指摘は的を射ているか？」を自分で判断すること。

---

## 11. 理解度チェックリスト

### 基本構文

- [ ] `let` と `const` の違いを説明できる
- [ ] `if / else if / else` で条件分岐を書ける
- [ ] `for` ループで繰り返し処理を書ける
- [ ] 関数を定義して呼び出せる
- [ ] アロー関数（`=>`）で関数を書ける
- [ ] テンプレートリテラルで文字列に変数を埋め込める

### 配列・オブジェクト

- [ ] 配列の `map` で要素を変換できる
- [ ] 配列の `filter` で条件に合う要素を抽出できる
- [ ] 配列の `find` で条件に合う最初の要素を取得できる
- [ ] スプレッド構文（`...`）の使い方がわかる
- [ ] 分割代入でオブジェクトや配列から値を取り出せる
- [ ] オブジェクトの作成とプロパティへのアクセスができる

### DOM操作

- [ ] `querySelector` で要素を取得できる
- [ ] `addEventListener` でイベントを設定できる
- [ ] `textContent` や `innerHTML` で要素の内容を変更できる
- [ ] `createElement` + `appendChild` で要素を追加できる
- [ ] `remove()` で要素を削除できる

### 非同期処理・fetch

- [ ] `async/await` でAPIからデータを取得できる
- [ ] `try/catch` でエラーハンドリングができる
- [ ] `fetch` → `response.json()` → データ表示の流れを書ける
- [ ] 「非同期処理とは何か」をざっくり説明できる

### エラー対処

- [ ] Consoleのエラーメッセージを読んで、原因の手がかりを得られる
- [ ] `console.log` を使って変数の値を確認するデバッグができる
- [ ] 「どこまで動いていて、どこでおかしくなるか」を切り分けられる

### AI活用

- [ ] AIに質問する時「3点セット」（やりたいこと・コード・問題）を添えられる
- [ ] AIにコードレビューを依頼して、指摘を反映できる
- [ ] AIが書いたコードを1行ずつ説明できる（説明できないコードは使わない）

---

## 次のステップ

チェックリストが全部埋まったら、**Phase 4: React** に進もう。

Phase 3で書いたコード（特にTodoアプリ）は、Phase 4で「Reactで書き直す」課題がある。そうすると「素のJavaScript」と「React」の違いが体感でわかるようになる。
