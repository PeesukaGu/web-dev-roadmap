# Phase 5: Node.js / バックエンド / DB + AI API

> **ゴール：APIサーバーを作り、DBと連携でき、AI APIをアプリに組み込める**
> **期間目安：6〜8週間（週数時間ペース）**

---

## 目次

1. [バックエンドとは](#1-バックエンドとは)
2. [Node.js基礎](#2-nodejs基礎)
3. [Express](#3-express)
4. [REST API設計](#4-rest-api設計)
5. [データベース基礎](#5-データベース基礎)
6. [ORM（Prisma）](#6-ormprisma)
7. [認証の基礎](#7-認証の基礎)
8. [バリデーション](#8-バリデーション)
9. [AI API連携](#9--ai-api連携)
10. [演習問題](#10-演習問題)
11. [理解度チェックリスト](#11-理解度チェックリスト)

---

## 1. バックエンドとは

Phase 1で学んだ「クライアント・サーバー」の関係を思い出してほしい。

- **フロントエンド**（Phase 1〜4でやったこと）：ブラウザ側。ユーザーの目に見える部分
- **バックエンド**（Phase 5でやること）：サーバー側。データの保存・取得・処理を担当

「ユーザーが画面からTodoを追加 → サーバーに保存 → 次にアクセスした時も残ってる」。この「サーバーに保存」の部分を作るのがバックエンドの仕事。

---

## 2. Node.js基礎

### 2.1 Node.jsとは

Phase 2で既にインストール済みのNode.js。ブラウザの外でJavaScriptを動かすための実行環境。

ブラウザのJavaScriptは「画面の操作」が中心だったが、Node.jsでは「ファイルの読み書き」「サーバーの起動」「データベース接続」など、サーバーでやりたいことができる。

### 2.2 Node.jsでファイルを実行

```javascript
// hello.js
console.log("Hello from Node.js!");
```

```bash
node hello.js
# → Hello from Node.js!
```

ブラウザではなく、ターミナルに出力される。

### 2.3 npmパッケージ管理

```bash
npm init -y                  # package.json を作成
npm install express          # expressパッケージをインストール
npm install prisma --save-dev  # 開発用パッケージをインストール
```

`package.json` にインストールしたパッケージの一覧が記録される。他の人が同じプロジェクトをセットアップする時は `npm install` するだけで全部入る。

---

## 3. Express

### 3.1 Expressとは

Node.jsでWebサーバーを作るためのフレームワーク。「このURLにアクセスされたら、こういうデータを返す」というルールを簡単に書ける。

> **雑学ポイント：** Express.jsは、Rubyの軽量フレームワーク「Sinatra」に触発されて作られた。よく聞く「MERN スタック」は MongoDB + **E**xpress + React + Node.js の頭文字。Express はnpmで毎週数千万回ダウンロードされている、Node.js界で最もメジャーなフレームワーク。

### 3.2 `require` と `import` の違い

Phase 3で `import/export`（ES Modules）を学んだが、Node.jsの世界では **`require`**（CommonJS）という別の書き方が今でも広く使われている。

```javascript
// ES Modules（Phase 3で学んだ書き方）
import express from "express";

// CommonJS（Node.jsで伝統的に使われる書き方）
const express = require("express");
```

どちらも「他のファイルやパッケージを読み込む」という機能は同じ。このロードマップのバックエンドの例では `require` を使っているが、それは多くのNode.jsのチュートリアルやライブラリが `require` を前提にしているため。

> ES ModulesをNode.jsで使うには `package.json` に `"type": "module"` を追加する必要がある。プロジェクトの方針に合わせてどちらかに統一しよう。

### 3.3 最小のサーバー

```javascript
// server.js
const express = require("express");
const app = express();

app.use(express.json()); // フロントから送られてくるJSON形式のデータを読み取れるようにする設定。これがないと req.body が空になる

app.get("/", (req, res) => {
  res.json({ message: "Hello, API!" });
});

app.listen(3000, () => {
  console.log("サーバー起動: http://localhost:3000");
});
```

```bash
node server.js
```

ブラウザで `http://localhost:3000` を開くと `{"message":"Hello, API!"}` が返ってくる。

### 3.4 ルーティング

「このURLにこのメソッドでアクセスされたら、この処理をする」を定義する。

```javascript
// 全件取得
app.get("/api/todos", (req, res) => {
  res.json(todos);
});

// 1件取得
app.get("/api/todos/:id", (req, res) => {
  const todo = todos.find((t) => t.id === Number(req.params.id));
  if (!todo) return res.status(404).json({ error: "見つからない" });
  res.json(todo);
});

// 新規作成
app.post("/api/todos", (req, res) => {
  const { text } = req.body;
  const newTodo = { id: Date.now(), text, done: false };
  todos.push(newTodo);
  res.status(201).json(newTodo);
});

// 更新
app.put("/api/todos/:id", (req, res) => {
  const todo = todos.find((t) => t.id === Number(req.params.id));
  if (!todo) return res.status(404).json({ error: "見つからない" });
  Object.assign(todo, req.body);
  res.json(todo);
});

// 削除
app.delete("/api/todos/:id", (req, res) => {
  const index = todos.findIndex((t) => t.id === Number(req.params.id));
  if (index === -1) return res.status(404).json({ error: "見つからない" });
  todos.splice(index, 1);
  res.status(204).send();
});
```

### 3.5 ミドルウェア

リクエストが来てからレスポンスを返すまでの「途中処理」。ログ出力、認証チェック、エラーハンドリングなどに使う。

```javascript
// 全リクエストのログを出すミドルウェア
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next(); // 次の処理に進む。next() を呼ばないとリクエストがここで止まり、レスポンスが返らなくなる
});
```

---

## 4. REST API設計

### 4.1 RESTとは

> **雑学ポイント：** RESTは2000年にRoy Fieldingが博士論文で定義した。彼はHTTP仕様の主要著者の一人でもある。ちなみにHTTPステータスコード「418 I'm a teapot（私はティーポットです）」はエイプリルフールのジョークとして作られたが、正式な仕様として残り続けている。

APIの設計ルール。「このURLにこのメソッドでアクセスしたら、こういうデータが返る」を統一的に設計する考え方。

### 4.2 HTTPメソッド

| メソッド | 用途 | 例 |
|---------|------|-----|
| GET | データの取得 | 全Todoを取得、ユーザー情報を取得 |
| POST | データの新規作成 | 新しいTodoを追加 |
| PUT | データの更新（全体） | Todoの内容を変更 |
| PATCH | データの更新（一部） | Todoの完了状態だけ変更 |
| DELETE | データの削除 | Todoを削除 |

### 4.3 ステータスコード

| コード | 意味 | いつ返すか |
|--------|------|-----------|
| 200 | OK（成功） | データ取得成功、更新成功 |
| 201 | Created（作成成功） | 新規作成成功 |
| 204 | No Content（内容なし） | 削除成功 |
| 400 | Bad Request（不正なリクエスト） | バリデーションエラー |
| 404 | Not Found（見つからない） | 指定IDのデータがない |
| 500 | Internal Server Error | サーバー側のバグ |

### 4.4 APIのURL設計

```
GET    /api/todos          → 全件取得
GET    /api/todos/:id      → 1件取得
POST   /api/todos          → 新規作成
PUT    /api/todos/:id      → 更新
DELETE /api/todos/:id      → 削除
```

URLは「名詞」（todos）で表し、動作は「HTTPメソッド」（GET/POST/PUT/DELETE）で表す。`/api/deleteTodo` のようにURLに動詞を入れるのはNG。メソッドで動作を区別すれば、URLがシンプルで統一的になり、チーム内で「このURLは何をする？」が迷わなくなる。

---

## 5. データベース基礎

### 5.1 なぜDBが必要か

Phase 4までのアプリでは、データを配列に入れていた。ページをリロードしたら消える。バックエンドの配列も、サーバーを再起動したら消える。

データベース（DB）は**データを永続的に保存する**仕組み。電源を切ってもデータが残る。

> **雑学ポイント：** リレーショナルデータベースの概念は1970年にIBMのEdgar F. Coddが発表した論文が起源。SQLは元々「SEQUEL（Structured English Query Language）」という名前だったが、商標の問題で「SQL」に短縮された。50年以上経った今でもSQLは現役で、世界中のデータの大半はRDBに格納されている。

### 5.2 RDB（リレーショナルデータベース）

データを「表（テーブル）」で管理する。Excelのスプレッドシートをイメージするとわかりやすい。

**usersテーブル：**

| id | name | email | created_at |
|----|------|-------|------------|
| 1 | 田中 | tanaka@example.com | 2025-01-01 |
| 2 | 佐藤 | sato@example.com | 2025-01-02 |

**todosテーブル：**

| id | text | done | user_id |
|----|------|------|---------|
| 1 | 買い物 | false | 1 |
| 2 | 掃除 | true | 1 |
| 3 | 読書 | false | 2 |

`user_id` のように、別テーブルのデータを参照する仕組みを**リレーション（関連）**と呼ぶ。

### 5.3 SQL

データベースへの命令を書く言語。

```sql
-- 全件取得
SELECT * FROM users;

-- 条件付き取得
SELECT * FROM users WHERE name = '田中';

-- 新規追加
INSERT INTO users (name, email) VALUES ('鈴木', 'suzuki@example.com');

-- 更新
UPDATE users SET name = '田中太郎' WHERE id = 1;

-- 削除
DELETE FROM users WHERE id = 2;
```

全部覚える必要はない。「こういうSQLで操作する」感覚がつかめればOK。実際の開発ではORMを使うことが多い。

---

## 6. ORM（Prisma）

### 6.1 ORMとは

SQLを直接書かずに、JavaScriptのコードでデータベースを操作する仕組み。Prismaはその中でも人気のあるORM。

### 6.2 Prismaのセットアップ

```bash
npm install prisma --save-dev    # prismaパッケージを開発用にインストール
npm install @prisma/client       # コードからDBを操作するためのクライアント
npx prisma init --datasource-provider sqlite  # Prismaの初期設定（SQLiteを使う）
```

> **💡 `npx` とは？**
> `npm` が「パッケージをインストールする」コマンドなのに対し、`npx` は「パッケージに含まれるコマンドを実行する」ためのもの。`npx prisma init` は「インストールしたprismaパッケージの init コマンドを実行する」という意味。

### 6.3 スキーマ定義

```prisma
// prisma/schema.prisma
model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  todos     Todo[]
  createdAt DateTime @default(now())
}

model Todo {
  id        Int      @id @default(autoincrement())
  text      String
  done      Boolean  @default(false)
  user      User     @relation(fields: [userId], references: [id])
  userId    Int
  createdAt DateTime @default(now())
}
```

```bash
npx prisma migrate dev --name init  # スキーマの定義をもとにDBにテーブルを実際に作成する
```

> **💡 マイグレーションとは？**
> 「スキーマ（設計図）の変更をDBに反映する」操作のこと。テーブルの追加やカラムの変更など、DBの構造を更新する時に使う。`--name init` はこのマイグレーションにつける名前（「初回作成」の意味で init としている）。

### 6.4 CRUD操作

```javascript
const { PrismaClient } = require("@prisma/client");
const prisma = new PrismaClient();

// 全件取得
const todos = await prisma.todo.findMany();

// 条件付き取得
const todo = await prisma.todo.findUnique({ where: { id: 1 } });

// 新規作成
const newTodo = await prisma.todo.create({
  data: { text: "買い物", userId: 1 },
});

// 更新
const updated = await prisma.todo.update({
  where: { id: 1 },
  data: { done: true },
});

// 削除
await prisma.todo.delete({ where: { id: 1 } });

// リレーション付きで取得
const userWithTodos = await prisma.user.findUnique({
  where: { id: 1 },
  include: { todos: true },
});
```

SQLを書かなくてもJavaScriptのメソッドでDB操作できる。

---

## 7. 認証の基礎

今の段階では深入りしない。「こういう仕組みがある」レベルでOK。

### 7.1 なぜ認証が必要か

> **雑学ポイント：** 世界で最も多く使われているパスワードは今でも「123456」。セキュリティの専門家が毎年集計を出しており、「password」「qwerty」なども常連。パスワードのハッシュ化が重要なのは、データベースが流出した時に管理者ですら元のパスワードを読めないようにするため。

「誰がアクセスしているか」を判別する仕組み。認証がないと、誰でも他人のデータを見たり消したりできてしまう。

### 7.2 セッション vs JWT

| 方式 | 仕組み | 特徴 |
|------|--------|------|
| セッション | サーバーがユーザー情報を記憶。クッキー（ブラウザに小さなデータを保存する仕組み）にIDを保存 | 古典的で枯れた仕組み |
| JWT | トークン（暗号化された文字列）をクライアントが保持 | サーバーが状態を持たなくて済む |

実際にどちらを使うかはプロジェクト次第。Phase 6以降で必要に応じて深掘りする。

---

## 8. バリデーション

### 8.1 なぜバリデーションが必要か

ユーザーからの入力は**信用してはいけない**。空文字、異常に長い文字列、予想外の型……何が来るかわからない。サーバー側で必ずチェックする。

### 8.2 基本的なバリデーション

```javascript
app.post("/api/todos", (req, res) => {
  const { text } = req.body;

  // バリデーション
  if (!text || typeof text !== "string") {
    return res.status(400).json({ error: "textは必須です" });
  }
  if (text.length > 200) {
    return res.status(400).json({ error: "textは200文字以内にしてください" });
  }

  // OK → 保存処理
  // ...
});
```

---

## 9. AI API連携

ここまでのPhaseで「fetchでAPIを叩く」「Expressでサーバーを作る」を学んだ。AI APIの組み込みは、この2つの知識を組み合わせた**「もう1つのAPI連携」でしかない**。特別なAI知識は不要。

### 9.1 AI APIの基本

| 項目 | 内容 |
|------|------|
| APIキー | AIサービスのアカウントを作って取得する。**絶対にフロントに置かない** |
| リクエスト形式 | `messages` 配列でユーザーとAIの会話を送る |
| レスポンス | AIの回答が返ってくる |
| コスト | 送受信の文字量（トークン数）に応じて課金される |

### 9.2 なぜバックエンド経由で呼ぶのか

```
❌ フロントから直接 → APIキーがブラウザに露出 → 誰でも使い放題 → 高額請求
✅ バックエンド経由 → APIキーはサーバーだけが持つ → 安全
```

### 9.3 最小実装

```javascript
// server.js（Express）
app.post("/api/chat", async (req, res) => {
  const { message } = req.body;

  if (!message) {
    return res.status(400).json({ error: "messageは必須です" });
  }

  try {
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-api-key": process.env.CLAUDE_API_KEY,
        "anthropic-version": "2023-06-01",
      },
      body: JSON.stringify({
        model: "claude-sonnet-4-20250514",
        max_tokens: 1024,
        messages: [{ role: "user", content: message }],
      }),
    });

    const data = await response.json();
    res.json({ reply: data.content[0].text });
  } catch (error) {
    console.error("AI API Error:", error);
    res.status(500).json({ error: "AI APIの呼び出しに失敗しました" });
  }
});
```

**分解すると：**
1. フロントから `POST /api/chat` にメッセージが来る
2. サーバーがClaude APIに代わりにリクエストを送る
3. Claude APIの回答をフロントに返す

fetchしてJSONを受け取る。Phase 3でやったことと全く同じ構造。

### 9.4 プロンプトの基本

AI APIには `messages` 配列で会話を送る。各メッセージには `role` がある。

| role | 意味 |
|------|------|
| `system` | AIへの指示・設定（「あなたは〇〇です」的なもの） |
| `user` | ユーザーの発言 |
| `assistant` | AIの回答 |

```javascript
messages: [
  { role: "user", content: "JavaScriptのPromiseを初心者向けに説明して" },
]
```

systemメッセージを使うと、AIの振る舞いを制御できる。

```javascript
// Anthropic APIの場合、systemは別パラメータで指定
body: JSON.stringify({
  model: "claude-sonnet-4-20250514",
  max_tokens: 1024,
  system: "あなたは書籍管理アプリのアシスタントです。書籍に関する質問に簡潔に答えてください。",
  messages: [{ role: "user", content: message }],
})
```

### 9.5 コスト管理

| 項目 | 説明 |
|------|------|
| トークン | テキストを分割した最小単位。日本語1文字≒1〜2トークン。英語では1トークン≒4文字 |
| max_tokens | AIの回答の最大長。大きくするとコストが増える |
| 料金 | 入力トークン + 出力トークンで計算。モデルによって異なる |

開発中は `max_tokens` を小さめ（256〜1024）に設定しておくと、思わぬ出費を防げる。

> **雑学ポイント：** AI の「トークン」という概念は自然言語処理（NLP）の分野に由来する。英語は比較的効率がよく1単語≒1〜2トークンだが、日本語は1文字で1〜2トークン消費するため、同じ意味の文章でも日本語の方がトークン数が多くなりやすい。APIの料金にも影響するので、プロンプトの効率を意識することが大事。

---

## 10. 演習問題

### 演習1：Todo REST APIを作る

Express + Prisma で Todo の REST API を作ろう。

**要件：**
- `GET /api/todos` → 全件取得
- `GET /api/todos/:id` → 1件取得
- `POST /api/todos` → 新規作成（textを受け取る）
- `PUT /api/todos/:id` → 更新（text, doneを受け取る）
- `DELETE /api/todos/:id` → 削除
- データはSQLite（Prisma経由）に保存
- バリデーション：textは空文字不可、200文字以内

**確認方法：** ブラウザで直接URLを叩くか、VS Codeの拡張機能「REST Client」や「Thunder Client」を使うと便利。

---

### 演習2：React × APIのフルスタック化

Phase 4で作ったTodoアプリ（React）と、演習1で作ったAPI（Express）を接続しよう。

**要件：**
- React側からfetchで各APIを呼び出す
- 追加・削除・更新がDB経由で永続化される
- ローディング表示・エラー表示を入れる

**ポイント：** CORSエラーが出たら `cors` パッケージをインストールして設定する。CORS（Cross-Origin Resource Sharing）はブラウザのセキュリティ機能で、フロント（例: `localhost:5173`）とバックエンド（例: `localhost:3000`）が別のポート（=別のオリジン）で動いていると、デフォルトで通信がブロックされる。`cors` パッケージでこれを許可する。

```bash
npm install cors
```

```javascript
const cors = require("cors");
app.use(cors());
```

---

### 演習3：ログイン機能の追加

簡易的なユーザー登録・ログイン機能を追加しよう。

**要件：**
- `POST /api/register` → ユーザー登録（name, email, password）
- `POST /api/login` → ログイン（email, password）
- パスワードはハッシュ化して保存する（`bcrypt`を使う）
- ログイン成功時にトークン（JWT）を返す

> 完璧なセキュリティは求めない。「認証の基本的な流れ」を体験するのが目的。

---

### 演習4：簡易AIチャット機能の追加

バックエンドにAI APIとの連携エンドポイントを作り、フロント側にチャットUIを追加しよう。

**要件：**
- `POST /api/chat` → ユーザーのメッセージをAI APIに送って回答を返す
- React側にチャット画面を作る（入力欄 + 送信ボタン + 会話履歴の表示）
- APIキーは `.env` ファイルで管理
- ローディング中は「考え中...」を表示

**余裕があれば：**
- 書籍管理アプリにAI要約機能を追加（書籍のあらすじをAIに自動生成させる）
- 会話履歴を `messages` 配列に持たせて、文脈のある対話を実現

---

## 11. 理解度チェックリスト

### Node.js・Express

- [ ] Node.jsでJavaScriptファイルを実行できる
- [ ] `npm install` でパッケージをインストールできる
- [ ] Expressで基本的なAPIサーバーを起動できる
- [ ] ルーティング（GET/POST/PUT/DELETE）を設定できる

### REST API

- [ ] HTTPメソッド（GET/POST/PUT/DELETE）の使い分けを説明できる
- [ ] 主要なステータスコード（200, 201, 400, 404, 500）の意味がわかる
- [ ] RESTful なURLを設計できる

### データベース

- [ ] RDBの「テーブル」「行」「列」の概念を説明できる
- [ ] 基本的なSQL（SELECT/INSERT/UPDATE/DELETE）を書ける
- [ ] Prismaでスキーマを定義し、CRUD操作ができる
- [ ] リレーション（1対多）の概念を理解している

### フルスタック連携

- [ ] ReactフロントとExpress APIを接続できる
- [ ] CORSの問題を解消できる

### 認証・バリデーション

- [ ] 「なぜ認証が必要か」を説明できる
- [ ] 入力バリデーションの必要性を理解している

### AI API

- [ ] AI APIをバックエンド経由で呼び出し、フロントに結果を表示できる
- [ ] APIキーを `.env` で管理し、フロントに露出させない理由を説明できる
- [ ] `messages` 配列の構造（role, content）を理解している
- [ ] `max_tokens` やコストの概念を理解している

---

## 次のステップ

チェックリストが全部埋まったら、**Phase 6: 実務準備** に進もう。

ここまでで「フロントエンド → バックエンド → DB → AI連携」と、Webアプリの全レイヤーを一通り触った。Phase 6では、チーム開発に入るための「Git」「コードレビュー」「テスト」などを学ぶ。
