# Phase 4: React + AIコード支援

> **ゴール：Reactでコンポーネントベースの開発ができ、AIコード支援ツールを使える**
> **期間目安：6〜8週間（週数時間ペース）**

---

## 目次

1. [Reactとは](#1-reactとは)
2. [環境構築](#2-環境構築)
3. [JSX](#3-jsx)
4. [コンポーネント](#4-コンポーネント)
5. [State（状態管理）](#5-state状態管理)
6. [useEffect（副作用）](#6-useeffect副作用)
7. [リスト表示と条件付きレンダリング](#7-リスト表示と条件付きレンダリング)
8. [React Router](#8-react-router)
9. [スタイリング](#9-スタイリング)
10. [TypeScriptの基礎](#10-typescriptの基礎)
11. [AI活用：開発パートナーとしてのAI](#11--ai活用開発パートナーとしてのai)
12. [演習問題](#12-演習問題)
13. [理解度チェックリスト](#13-理解度チェックリスト)

---

## 1. Reactとは

Phase 3で作ったTodoアプリを思い出してほしい。DOM操作で `createElement` して `appendChild` して……結構面倒だったはず。

Reactは、あの面倒なDOM操作を**自動でやってくれる**ライブラリ。「こういう見た目にしたい」と書くだけで、Reactが勝手にDOMを更新してくれる。

> **雑学ポイント：** ReactはFacebook（現Meta）の社内ツールとして2011年に誕生し、最初にFacebookのニュースフィードで使われた。2013年にオープンソースとして公開された時、「HTMLとJavaScriptを混ぜるなんて正気じゃない」と多くの開発者が批判した。しかし今やReactは世界で最も使われているフロントエンドライブラリになった。

```
素のJavaScript: 「この要素を作って、ここに追加して、この属性を変えて……」（手続き的）
React:          「このデータの時、画面はこうなる」（宣言的）
```

### 1.1 コンポーネントという考え方

ReactではUIを **コンポーネント** という部品に分割して作る。

```
ページ全体
├── ヘッダー（Headerコンポーネント）
├── メインコンテンツ
│   ├── 検索バー（SearchBarコンポーネント）
│   └── カード一覧（CardListコンポーネント）
│       ├── カード（Cardコンポーネント）
│       ├── カード（Cardコンポーネント）
│       └── カード（Cardコンポーネント）
└── フッター（Footerコンポーネント）
```

レゴブロックのように、小さな部品を組み合わせてページを作る。同じ部品は使い回せる。

---

## 2. 環境構築

### 2.1 Node.jsの確認

Reactの開発にはNode.jsが必要。Phase 2でnvm経由でインストール済みのはず。念のため確認しよう。

```bash
node -v    # v20.x.x のように表示されればOK
npm -v     # npmのバージョンが表示されればOK
```

表示されない場合は、Phase 2の「Node.jsのインストール」を見直すこと。

### 2.2 npm とは

**npm**（Node Package Manager）は、JavaScriptのパッケージ（他の人が作った便利なプログラム）を管理するツール。Reactもnpmでインストールする。

### 2.3 プロジェクトの作成

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

> **雑学ポイント：** 「Vite」はフランス語で「速い」という意味で、発音は「ヴィート」。Vue.jsの作者であるEvan You（中国系アメリカ人）が開発した。従来のビルドツール（Webpack等）は起動に数十秒かかることがあったが、Viteは数百ミリ秒で起動する。

このコマンドの意味：
- `npm create vite@latest` = Vite（ヴィート）というビルドツールの最新版でプロジェクトを作成
- `my-react-app` = プロジェクト名（好きな名前でOK）
- `-- --template react` = 「Reactのテンプレートを使う」というオプション
- `npm install` = プロジェクトに必要なパッケージを一括インストール
- `npm run dev` = 開発サーバーを起動

ブラウザで `http://localhost:5173` を開いて、Reactのデモページが表示されたらOK。

### 2.4 プロジェクトの構成

```
my-react-app/
├── node_modules/    ← npm installで入るパッケージ群。自動管理されるフォルダなので手動で変更しない
├── public/          ← 静的ファイル（画像など）
├── src/             ← ★ここが主戦場
│   ├── App.jsx      ← メインのコンポーネント
│   ├── main.jsx     ← エントリーポイント（アプリが最初に実行される起点ファイル）
│   └── App.css      ← スタイル
├── index.html
├── package.json     ← プロジェクトの設定・依存パッケージの一覧
└── vite.config.js   ← Viteの設定
```

コードを書くのは基本的に `src/` フォルダの中だけ。

---

## 3. JSX

### 3.1 JSXとは

React独自の書き方で、「JavaScriptの中にHTMLっぽいものを書ける」仕組み。

```jsx
const App = () => {
  return (
    <div>
      <h1>Hello, React!</h1>
      <p>これはJSXです</p>
    </div>
  );
};
```

見た目はHTMLにそっくりだが、実際にはJavaScript。だから、JavaScriptの式を埋め込める。

### 3.2 HTMLとの違い

| HTML | JSX | 理由 |
|------|-----|------|
| `class="..."` | `className="..."` | `class` はJSで別の意味を持つ単語（予約語）なので、代わりに `className` を使う |
| `for="..."` | `htmlFor="..."` | `for` はJSのループで使う単語（予約語）なので、代わりに `htmlFor` を使う |
| `<br>` | `<br />` | 閉じタグが必須 |
| `style="color: red"` | `style={{ color: "red" }}` | オブジェクトで渡す |

### 3.3 式の埋め込み

`{}` の中にJavaScriptの式を書ける。

```jsx
const name = "田中";
const items = ["りんご", "バナナ", "みかん"];

return (
  <div>
    <h1>こんにちは、{name}さん！</h1>
    <p>アイテム数：{items.length}個</p>
    <p>計算結果：{1 + 2 + 3}</p>
  </div>
);
```

---

## 4. コンポーネント

### 4.1 関数コンポーネント

Reactのコンポーネントは、JSXを返す関数。

```jsx
// Greeting.jsx
const Greeting = () => {
  return <h1>こんにちは！</h1>;
};

export default Greeting;
```

```jsx
// App.jsx で使う
import Greeting from "./Greeting";

const App = () => {
  return (
    <div>
      <Greeting />
    </div>
  );
};
```

### 4.2 props

親コンポーネントから子コンポーネントにデータを渡す仕組み。

```jsx
// UserCard.jsx
const UserCard = ({ name, age }) => {
  return (
    <div className="card">
      <h2>{name}</h2>
      <p>{age}歳</p>
    </div>
  );
};

export default UserCard;
```

```jsx
// App.jsx
import UserCard from "./UserCard";

const App = () => {
  return (
    <div>
      <UserCard name="田中" age={25} />
      <UserCard name="佐藤" age={30} />
    </div>
  );
};
```

propsはHTMLの属性のように書く。文字列はクォートで、数値や変数は `{}` で渡す。

### 4.3 children

タグの中に挟んだ内容は `children` として受け取れる。

```jsx
const Card = ({ children, title }) => {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div>{children}</div>
    </div>
  );
};

// 使う側
<Card title="お知らせ">
  <p>明日は休みです。</p>
  <p>ゆっくり休んでください。</p>
</Card>
```

---

## 5. State（状態管理）

### 5.1 useStateとは

> **雑学ポイント：** Reactの核心技術「仮想DOM（Virtual DOM）」は、ブラウザのDOMを直接いじる代わりに、メモリ上に軽量なコピーを作って差分だけを反映する仕組み。ゲームの世界で使われていた「ダブルバッファリング」という技術にヒントを得ている。これにより、大量のUI更新があっても画面がカクつかない。

コンポーネントの中で「変わる値」を管理する仕組み。ボタンを押したらカウントが増える、入力欄に文字を打つ、チェックボックスを切り替える……こういった変化するデータを扱う。

```jsx
import { useState } from "react";

const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>カウント：{count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(0)}>リセット</button>
    </div>
  );
};
```

- `count`：現在の値（state）
- `setCount`：値を更新する関数（setter）
- `useState(0)`：初期値は `0`

**重要：stateを直接変更してはダメ。必ずsetter関数を使う。**

```javascript
// ❌ ダメ
count = count + 1;

// ✅ OK
setCount(count + 1);
```

### 5.2 フォームの制御

```jsx
const TodoForm = () => {
  const [text, setText] = useState("");

  const handleSubmit = (e) => {
    // e = イベントオブジェクト（発生したイベントの情報が入っている）
    e.preventDefault();  // フォームの送信時にブラウザがページをリロードするデフォルト動作を止める
    console.log("入力値:", text);
    setText("");  // 入力欄をクリア
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Todoを入力"
      />
      <button type="submit">追加</button>
    </form>
  );
};
```

> **💡 つまずきポイント**
> Stateの更新は「即座に」反映されない。`setCount(count + 1)` の直後に `console.log(count)` しても、まだ古い値が表示される。Reactは次のレンダリングで新しい値を使う。この挙動に最初は混乱するが、慣れれば気にならなくなる。

---

## 6. useEffect（副作用）

### 6.1 useEffectとは

「コンポーネントが表示された時」「特定の値が変わった時」に実行したい処理を書く場所。APIからデータを取得する時によく使う。

```jsx
import { useState, useEffect } from "react";

const UserList = () => {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users");
        const data = await response.json();
        setUsers(data);
      } catch (error) {
        console.error("取得失敗:", error);
      } finally {
        setLoading(false);
      }
    };

    fetchUsers();
  }, []); // ← 空配列 = マウント時に1回だけ実行

  if (loading) return <p>読み込み中...</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
};
```

### 6.2 依存配列

`useEffect` の第2引数の配列が **依存配列**。

```jsx
useEffect(() => {
  // 処理
}, []);        // 空配列 → マウント時に1回だけ

useEffect(() => {
  // 処理
}, [count]);   // countが変わるたびに実行

useEffect(() => {
  // 処理
});            // 依存配列なし → 毎回のレンダリングで実行（ほぼ使わない）
```

> **💡 つまずきポイント**
> 依存配列はPhase 4で一番ハマるところ。「無限ループになった」「APIが何度も呼ばれる」のほとんどが依存配列のミス。困ったらまず依存配列を疑おう。

---

## 7. リスト表示と条件付きレンダリング

### 7.1 map + key

配列のデータを一覧表示する時は `map` を使う。各要素に一意の `key` をつけるのがルール。

```jsx
const TodoList = ({ todos }) => {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
};
```

`key` はReactが「どの要素が変わったか」を判別するために使う。配列のインデックスではなく、データ固有のIDを使うのがベスト。

### 7.2 条件付きレンダリング

```jsx
// 三項演算子
{isLoggedIn ? <p>ようこそ！</p> : <p>ログインしてください</p>}

// &&演算子（条件がtrueの時だけ表示）
{error && <p className="error">{error}</p>}

// early return
if (loading) return <p>読み込み中...</p>;
if (error) return <p>エラー: {error}</p>;
return <div>メインコンテンツ</div>;
```

---

## 8. React Router

> **雑学ポイント：** React Routerのような仕組みで作る「SPA（Single Page Application）」は、ページ遷移のたびにサーバーへリクエストを送らず、JavaScript側でURLと画面を切り替える。2004年にGoogleがGmailでこのアプローチを採用し、「Webアプリがデスクトップアプリ並みに快適に使える」ことを証明した。

### 8.1 インストール

```bash
npm install react-router-dom
```

### 8.2 基本的なルーティング

```jsx
// App.jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";
import Home from "./pages/Home";
import About from "./pages/About";
import UserDetail from "./pages/UserDetail";

const App = () => {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">ホーム</Link>
        <Link to="/about">概要</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:id" element={<UserDetail />} />
      </Routes>
    </BrowserRouter>
  );
};
```

### 8.3 URLパラメータ

```jsx
// pages/UserDetail.jsx
import { useParams } from "react-router-dom";

const UserDetail = () => {
  const { id } = useParams();

  return <h1>ユーザーID: {id}</h1>;
};
```

`/users/123` にアクセスすると、`id` が `"123"` になる。

---

## 9. スタイリング

プロジェクトに合わせて以下のいずれかを使う。

### CSS Modules

ファイル名を `.module.css` にすると、そのCSS内のクラス名がファイルごとに自動で区別される。これにより「別ファイルで同じクラス名を使ってもスタイルが衝突しない」。

```css
/* Button.module.css */
.button {
  background-color: #3b82f6;
  color: white;
  padding: 8px 16px;
  border-radius: 4px;
}
```

```jsx
import styles from "./Button.module.css";

const Button = ({ children }) => {
  return <button className={styles.button}>{children}</button>;
};
```

### Tailwind CSS

CSSを書かずに、HTMLのクラス名だけで見た目を制御する。

```jsx
const Button = ({ children }) => {
  return (
    <button className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">
      {children}
    </button>
  );
};
```

どちらを使うかはプロジェクト次第。メンターに確認しよう。

---

## 10. TypeScriptの基礎

Phase 4の後半から少しずつ導入する。最初は「propsに型をつける」ところから。

### 10.1 TypeScriptとは

JavaScriptに「型」を追加した言語。変数や関数の引数に「これは文字列」「これは数値」と宣言しておくと、間違った使い方をした時にエラーで教えてくれる。

> **雑学ポイント：** TypeScriptは2012年にMicrosoftが開発した。設計の中心人物であるAnders Hejlsbergは、C#やTurbo Pascalも設計したプログラミング言語界のレジェンド。当初は「JavaScriptに型なんて要らない」と反発もあったが、今では大規模プロジェクトの標準言語になっている。

### 10.2 基本的な型

```typescript
const name: string = "田中";
const age: number = 25;
const isActive: boolean = true;
const items: string[] = ["りんご", "バナナ"];
```

### 10.3 propsの型定義

```tsx
// UserCard.tsx（拡張子が.tsxに変わる）
type UserCardProps = {
  name: string;
  age: number;
  email?: string;  // ?がつくとオプション（なくてもOK）
};

const UserCard = ({ name, age, email }: UserCardProps) => {
  return (
    <div>
      <h2>{name}（{age}歳）</h2>
      {email && <p>{email}</p>}
    </div>
  );
};
```

今の段階では「propsに型をつけると安全になる」ことだけ理解しておけばOK。

---

## 11. AI活用：開発パートナーとしてのAI

Phase 4からAIの役割が変わる。「質問相手」から「一緒にコードを書くパートナー」に昇格。

### 11.1 AIコード支援ツール

| ツール | 特徴 | 導入コスト |
|--------|------|-----------|
| GitHub Copilot | VS Code内でコード補完。書きながらサジェストが出る | 月額課金（学生無料） |
| Claude Code | ターミナルから指示してコード生成・編集 | API課金 |
| Claude / ChatGPT | チャット形式でコード生成。コピペで使う | 無料枠あり |

どれを使うかはチームの予算や方針次第。最初はチャット形式（Claude / ChatGPT）で十分。

### 11.2 AIが生成したコードの受け入れ方

AIが書いたコードは、自販機の缶コーヒーみたいなもの。そのまま飲めるけど、味が好みかは自分で判断する必要がある。

**判断の3段階：**

| 判断 | 基準 |
|------|------|
| **全採用** | コードを読んで理解でき、自分の意図と一致している |
| **部分採用** | 一部は良いが、修正が必要な箇所がある |
| **却下** | 意図と違う、理解できない、または過度に複雑 |

### 11.3 AIへの指示の出し方

一発で完璧なコードを出させようとしない。段階的に依頼する。

```
❌ ダメな依頼
「ユーザー管理画面をReactで全部作って」

✅ 段階的な依頼
Step 1：「ユーザー情報を表示するUserCardコンポーネントの雛形を作って。
         propsはname, email, roleの3つ」
Step 2：「このUserCardにアバター画像の表示を追加して」
Step 3：「UserCardをリスト表示するUserListコンポーネントを作って。
         データはpropsで受け取る形で」
```

### 11.4 AIが苦手なこと

- プロジェクト固有のルール（命名規則、ディレクトリ構成など）
- 最新ライブラリのAPI（学習データより新しい仕様）
- 既存コードとの整合性
- 「なぜこう書くべきか」の設計判断

これらはAIに任せず、自分で判断するかメンターに相談する。

### 11.5 やってはいけないこと

- 理解していないAI生成コードをそのまま使う → **「このコード何してるの？」と聞かれて答えられないものは使わない**
- AIに「全部作って」と丸投げ → **部分的に依頼する**
- AIの提案を検証せずにマージする → **必ず動作確認してから採用する**

---

## 12. 演習問題

### 演習1：TodoアプリをReactで作り直す

Phase 3でDOM操作で作ったTodoアプリを、Reactで書き直そう。

**要件：**
- `useState` でTodoリストを管理
- 入力欄 + 追加ボタン
- 各Todoに削除ボタン
- 完了/未完了の切り替え（チェックボックス）

**コンポーネント分割の例：**
```
App
├── TodoForm（入力フォーム）
└── TodoList
    └── TodoItem（各Todo）
```

**比較ポイント：** Phase 3のDOM操作版と比べて「何が楽になったか」を実感すること。

---

### 演習2：書籍管理アプリ（一覧→詳細）

書籍データを一覧表示し、クリックすると詳細画面に遷移するアプリ。

**要件：**
- React Router で一覧ページ（`/`）と詳細ページ（`/books/:id`）を作る
- 書籍データは配列で管理（APIは使わなくてOK）
- 一覧ページ：書籍のタイトルと著者を表示。タイトルをクリックで詳細へ
- 詳細ページ：タイトル、著者、あらすじ、出版年を表示。「戻る」リンクあり

---

### 演習3：API連携 + ローディング・エラー表示

外部APIからデータを取得して、ローディングとエラーを適切に処理するアプリ。

**要件：**
- `useEffect` + `fetch` でAPI（`https://jsonplaceholder.typicode.com/posts`）からデータ取得
- ローディング中：「読み込み中...」を表示
- エラー時：エラーメッセージを表示
- 成功時：投稿タイトルの一覧を表示

---

### 演習4：AIコード支援を使って実装

演習1〜3のいずれかで、AIコード支援を意識的に使って実装しよう。

**やること：**
1. AIに部分的な実装を依頼する（例：「このコンポーネントにローディング表示を追加して」）
2. AIの提案コードを読んで理解する
3. 採用/部分採用/却下を判断する
4. 最終的に、**「AIに書かせた部分」と「自分で書いた部分」を区別して報告する**

**報告フォーマット例：**
```
【自分で書いた部分】
- コンポーネントの全体構成、state設計
- TodoFormのフォーム制御ロジック

【AIに依頼した部分】
- TodoItemの削除機能の実装 → 全採用
- CSS Modulesのスタイリング → 部分採用（色は自分で変更）

【AIの提案を却下した部分】
- useReducerへのリファクタリング提案 → 今の段階では複雑すぎるので見送り
```

---

## 13. 理解度チェックリスト

### React基礎

- [ ] Reactの開発環境（Vite）をセットアップできる
- [ ] JSXでHTMLとの違い（className, htmlFor, 閉じタグ）を理解している
- [ ] 関数コンポーネントを作成し、exportできる
- [ ] propsで親から子にデータを渡せる

### State・Effect

- [ ] `useState` でstateを定義・更新できる
- [ ] フォームの入力値を `useState` + `onChange` で制御できる
- [ ] `useEffect` でマウント時にAPIデータを取得できる
- [ ] 依存配列の意味を理解している（空配列 = 1回だけ）

### リスト・ルーティング

- [ ] `map` + `key` でリスト表示ができる
- [ ] 条件付きレンダリング（三項演算子、`&&`、early return）を使える
- [ ] React Router で複数ページのアプリを構築できる
- [ ] `useParams` でURLパラメータを取得できる

### スタイリング・型

- [ ] CSS Modules または Tailwind CSS でスタイルを適用できる
- [ ] TypeScriptでpropsの型定義ができる

### コンポーネント設計

- [ ] 「このUIをどう分割するか」を自分で判断できる
- [ ] 「どのコンポーネントがstateを持つべきか」を考えられる

### AI活用

- [ ] AIが提案したコードの良し悪しを判断できる（全部受け入れない）
- [ ] AIへの指示を段階的に出せる（一発で完璧を求めない）
- [ ] 「AIに書かせた部分」と「自分で書いた部分」を区別して報告できる
- [ ] AIが苦手な領域（プロジェクト固有ルール等）を理解している

---

## 次のステップ

チェックリストが全部埋まったら、**Phase 5: Node.js / バックエンド / DB** に進もう。

ここまでは「フロントエンド」（ブラウザ側で動く部分）を作ってきた。Phase 5からは「バックエンド」（サーバー側で動く部分）を作り、Phase 4で作ったReactアプリと接続する。フルスタック（フロント+バック）の完成が見えてくる。
