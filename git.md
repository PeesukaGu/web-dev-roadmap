# Git入門

> **ゴール：Gitの基本概念を理解し、ローカル・リモートの操作、ブランチ管理、チーム開発のワークフローを実践できるようになる**
> **位置づけ：Phase 6（実務準備）の補足ドキュメント**
> **前提：Phase 2（開発環境構築）を修了済み**

---

## 目次

1. [Gitとは](#1-gitとは)
2. [リポジトリの基本](#2-リポジトリの基本)
3. [ファイルの状態と基本コマンド](#3-ファイルの状態と基本コマンド)
4. [コミットの管理](#4-コミットの管理)
5. [ブランチ](#5-ブランチ)
6. [リモートリポジトリとGitHub](#6-リモートリポジトリとgithub)
7. [.gitignore](#7-gitignore)
8. [コンフリクトの解消](#8-コンフリクトの解消)
9. [変更の取り消し](#9-変更の取り消し)
10. [よくあるトラブルと対処法](#10-よくあるトラブルと対処法)
11. [演習問題](#11-演習問題)
12. [理解度チェックリスト](#12-理解度チェックリスト)

---

## 1. Gitとは

**ファイルの変更履歴を記録・管理する**ツール。「いつ、誰が、何を変えたか」をすべて記録し、過去の状態にいつでも戻せる。

Git以前の開発現場では、こんな光景が本当にあった。

```
プロジェクト/
├── report_最終版.docx
├── report_最終版_修正.docx
├── report_最終版_本当の最終.docx
├── report_最終版_本当の最終_v2.docx
└── report_提出用_これが本物.docx
```

コードでも同じことが起きていた。チーム開発でファイルをメールで送り合い、「Aさんが修正したファイル」と「Bさんが修正したファイル」をどうやって1つにするかで毎回揉めていた。

Gitはこの問題を根本から解決する。

> **雑学ポイント：** GitはLinuxカーネルの生みの親、リーナス・トーバルズが2005年に開発した。当時使っていたバージョン管理ツール（BitKeeper）が有料化したことへの反発から「じゃあ自分で作る」と開発を始め、約2週間でプロトタイプを完成させた。「Git」はイギリスの俗語で「嫌なヤツ」という意味。「自分のプロジェクトには自分の名前をつける（Linuxに続いて）」という冗談半分でこの名前にしたとのこと。

### 1.1 GitとGitHubの違い

混同しやすいが、別物。

| | Git | GitHub |
|--|-----|--------|
| 種類 | ソフトウェア（コマンドラインツール） | Webサービス |
| 役割 | 変更履歴の記録・管理 | Gitリポジトリのホスティング・共有 |
| 例え | Wordの「変更履歴の記録」機能 | Dropbox（共有クラウドストレージ） |
| 運営 | Linux Foundation（オープンソース） | Microsoft（2018年に買収） |

Git単体でもローカルで使える。GitHubはGitリポジトリをインターネット上に置いてチームで共有するためのサービス。GitHubと同種のサービスに GitLab、Bitbucket などがある。

---

## 2. リポジトリの基本

### 2.1 リポジトリとは

**プロジェクトのファイルと変更履歴をまとめて管理する場所**。「リポジトリ（repository）」は「倉庫」「貯蔵庫」という意味。

```
my-project/           ← このフォルダ全体がリポジトリ
├── .git/             ← Gitの管理情報（自動生成。触らない）
├── src/
│   └── index.js
├── package.json
└── README.md
```

`.git` フォルダの中に変更履歴がすべて入っている。このフォルダを消すとGitの管理情報がすべて消えるので触らないこと。

### 2.2 ローカルリポジトリとリモートリポジトリ

| | ローカルリポジトリ | リモートリポジトリ |
|--|-----------------|-----------------|
| 場所 | 自分のPC上 | GitHubなどのサーバー上 |
| 役割 | 普段の作業場所 | チームとの共有・バックアップ |
| 操作 | git add, commit, branch など | git push, pull, clone など |

```
自分のPC（ローカル）        インターネット上（リモート）
┌─────────────────┐         ┌─────────────────┐
│  ローカルリポジトリ │ ←push→  │  リモートリポジトリ │
│                 │ ←pull─  │   （GitHub等）   │
└─────────────────┘         └─────────────────┘
```

### 2.3 リポジトリの作成方法

**パターン1：新規プロジェクトをGit管理する（git init）**

```bash
mkdir my-project
cd my-project
git init
# → .git フォルダが作られる
```

**パターン2：既存のリモートリポジトリをローカルに取得する（git clone）**

```bash
git clone https://github.com/ユーザー名/リポジトリ名.git
# → リポジトリ名と同名のフォルダが作られ、中身が全部ダウンロードされる
```

実務では `git clone` から始まることがほとんど。新規プロジェクトでも、GitHubでリポジトリを先に作ってからcloneするのが一般的な流れ。

---

## 3. ファイルの状態と基本コマンド

### 3.1 ファイルの3つの状態

Gitが管理するファイルには3つの状態がある。

```
作業ディレクトリ     ステージングエリア      リポジトリ
（Working）    →   （Staging / Index）  →  （Repository）

  コードを書く        git add で追加         git commit で記録
```

| 状態 | 意味 |
|------|------|
| 作業ディレクトリ | 普段ファイルを編集する場所。「まだGitに記録されていない変更」がある場所 |
| ステージングエリア | 「次のコミットに含めたい変更」を一時的に置く場所。`git add` で追加する |
| リポジトリ | 変更が正式に記録された場所。`git commit` で確定する |

ステージングエリアが間にある理由：**「今回のコミットに含める変更」を選んで記録できるから**。変更した10ファイルのうち関連する5ファイルだけをコミットする、といった使い方ができる。

### 3.2 git status

**現在の状態を確認するコマンド。一番よく使う。**

```bash
git status
```

出力例：

```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   src/index.js    ← ステージング済み（次のcommitに含まれる）

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
        modified:   README.md       ← 変更あり、まだステージングしていない

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        src/utils.js               ← 新規ファイル（Gitが追跡していない）
```

### 3.3 git add

**変更をステージングエリアに追加するコマンド。**

```bash
# 特定のファイルを追加
git add src/index.js

# 特定のフォルダ以下をまとめて追加
git add src/

# 現在のフォルダ以下の変更をすべて追加
git add .

# 変更された内容を対話的に確認しながら追加
git add -p
```

> **⚠️ 注意：** `git add .` は便利だが、意図しないファイル（設定ファイル、パスワードが書かれたファイルなど）も追加してしまうことがある。`.gitignore` を適切に設定しておくこと（後述）。

### 3.4 git commit

**ステージングエリアの変更を記録するコマンド。**

```bash
# コミットメッセージを指定して記録
git commit -m "ログインフォームのバリデーションを追加"

# エディタを開いてメッセージを書く（長い説明が必要な時）
git commit
```

コミットは**スナップショット**。コミットした時点のすべてのファイルの状態が保存される。

### 3.5 git log

**変更履歴を確認するコマンド。**

```bash
# 基本（詳細表示）
git log

# 1行表示（見やすい）
git log --oneline

# グラフ表示（ブランチの分岐・統合が見える）
git log --oneline --graph --all

# 特定のファイルの履歴
git log --oneline src/index.js
```

`git log --oneline` の出力例：

```
a3f5c21 feat: ユーザー削除機能を追加
b2e9d18 fix: ログイン時のエラーハンドリングを修正
c1d8a07 feat: ログイン機能を実装
f0a4b91 初期コミット
```

左のランダムな文字列（`a3f5c21` など）は**コミットハッシュ**。コミットを一意に識別するID。`git checkout a3f5c21` のように使える。

### 3.6 git diff

**変更の差分を確認するコマンド。**

```bash
# 作業ディレクトリとステージングエリアの差分
git diff

# ステージングエリアと最新コミットの差分
git diff --staged

# 特定のコミット間の差分
git diff a3f5c21 b2e9d18
```

```diff
- const title = "古いタイトル";   ← 削除された行（赤）
+ const title = "新しいタイトル"; ← 追加された行（緑）
```

---

## 4. コミットの管理

### 4.1 コミットメッセージの書き方

何を変えたかが一目でわかるメッセージを書く。

```
❌ ダメなメッセージ
"fix"
"update"
"修正"
"あああ"

✅ 良いメッセージ
"ログインフォームのバリデーションを追加"
"TodoListのレンダリングパフォーマンスを改善"
"ユーザー削除時に関連データも削除されるよう修正"
```

### 4.2 Conventional Commits（コンベンショナルコミット）

実務のチーム開発では、メッセージの先頭に**タイプ（種別）**をつける慣習が広く使われている。

```
タイプ: 変更内容の要約

例：feat: ユーザー検索機能を追加
```

| タイプ | 意味 | 使う場面 |
|--------|------|----------|
| `feat` | 新機能 | ユーザーに見える新しい機能を追加した時 |
| `fix` | バグ修正 | 既存の不具合を修正した時 |
| `docs` | ドキュメント | READMEやコメントの追加・修正 |
| `style` | スタイル | インデント調整など、動作に影響しない変更 |
| `refactor` | リファクタリング | バグ修正・機能追加ではないコード改善 |
| `test` | テスト | テストコードの追加・修正 |
| `chore` | 雑務 | ビルド設定、ライブラリのアップデートなど |

### 4.3 git stash（一時退避）

作業中の変更を一時的に退避させるコマンド。「急ぎの修正が入ったが、今の作業を消したくない」時に使う。

```bash
# 現在の変更を退避
git stash

# 退避した一覧を確認
git stash list
# → stash@{0}: WIP on feature/add-login: a3f5c21 feat: ...

# 最新の退避を復元（取り出して一覧から削除）
git stash pop

# 最新の退避を確認だけする（一覧から消さない）
git stash apply
```

> **💡 stash vs Worktree**
> 急な割り込み作業への対処として、`git stash` より `git worktree` が便利な場合も多い。Worktreeは `stash pop` 時のコンフリクトリスクがなく、複数の作業を同時に進められる。詳細は `phase6-practice.md` の「Git Worktree」を参照。

### 4.4 コミットの修正

**直前のコミットメッセージを修正する（pushする前に）：**

```bash
git commit --amend -m "正しいメッセージ"
```

**直前のコミットに変更を追加する（pushする前に）：**

```bash
# 追加したいファイルをステージング
git add 追加したいファイル

# 直前のコミットに含める
git commit --amend --no-edit
```

> **⚠️ 注意：** `--amend` は「コミットを修正」するが、内部的には「古いコミットを削除して新しいコミットを作る」処理をしている。すでに `git push` した後に `--amend` すると履歴が書き換わり、チームメンバーに迷惑をかける。**push前のみ使用すること**。

---

## 5. ブランチ

### 5.1 ブランチとは

**「本線（main）から分岐して、独立した作業空間を作る」仕組み。**

```
main:    ────●────●────────────────●────  （本線：常に動く状態を保つ）
              \                  /
feature:       ●────●────●────●           （機能追加の作業）
```

ブランチを使わずに全員が `main` に直接コミットすると、誰かの未完成コードが他の全員に影響する。ブランチを使えば、作業を分離して安全に進められる。

### 5.2 ブランチ操作

```bash
# ブランチ一覧（現在のブランチに * がつく）
git branch

# リモートも含めたブランチ一覧
git branch -a

# ブランチを作成
git branch feature/add-login

# ブランチに切り替え（旧コマンド）
git checkout feature/add-login

# ブランチに切り替え（新コマンド。Git 2.23以降）
git switch feature/add-login

# ブランチを作成して同時に切り替え
git checkout -b feature/add-login
git switch -c feature/add-login  # switch版

# ブランチを削除（マージ済みのもの）
git branch -d feature/add-login

# ブランチを強制削除（マージしていなくても消す）
git branch -D feature/add-login
```

### 5.3 マージ

**ブランチの変更を別のブランチに統合するコマンド。**

```bash
# mainブランチに戻る
git switch main

# feature/add-login の変更を main に統合
git merge feature/add-login
```

**マージの種類：**

```
Fast-forward マージ（mainが変わっていない場合）：
main:     ────●────────────────●
               \              /
feature:        ●────●────●──

→ ブランチポインタが前に進むだけ。マージコミットは作られない。

Merge commit（mainも変わっていた場合）：
main:     ────●────●──────────●（マージコミット）
               \             /|
feature:        ●────●────●── |
```

マージコミットを常に作りたい場合は `--no-ff` オプションを使う：

```bash
git merge --no-ff feature/add-login
```

### 5.4 ブランチの命名規則

チームで一貫した命名をするとわかりやすい。

| プレフィックス | 用途 | 例 |
|--------------|------|----|
| `feature/` | 新機能の追加 | `feature/add-login` |
| `fix/` | バグ修正 | `fix/login-error` |
| `hotfix/` | 緊急の本番バグ修正 | `hotfix/payment-crash` |
| `docs/` | ドキュメント更新 | `docs/update-readme` |
| `refactor/` | リファクタリング | `refactor/auth-module` |

### 5.5 GitHub Flow（ブランチ戦略）

実務でよく使われるシンプルなワークフロー。

```
1. mainからブランチを切る
2. ブランチで作業・コミットする
3. GitHubにpushする
4. Pull Requestを出す
5. コードレビューを受ける
6. OKならmainにマージする
7. mainをデプロイする
```

ルール：**mainは常にデプロイできる状態**を保つ。

---

## 6. リモートリポジトリとGitHub

### 6.1 GitHubでリポジトリを作成する

1. [github.com](https://github.com) にログイン
2. 右上の「+」→「New repository」をクリック
3. リポジトリ名を入力（例：`my-project`）
4. 「Public」or「Private」を選択
5. 「Create repository」をクリック

### 6.2 リモートリポジトリの設定

```bash
# リモートリポジトリを追加（origin という名前をつける慣習）
git remote add origin https://github.com/ユーザー名/リポジトリ名.git

# リモートリポジトリの一覧を確認
git remote -v
# → origin  https://github.com/ユーザー名/リポジトリ名.git (fetch)
# → origin  https://github.com/ユーザー名/リポジトリ名.git (push)

# リモートリポジトリを削除（URLを間違えた時など）
git remote remove origin
```

`origin` はリモートリポジトリの「ニックネーム」。`origin` という名前が慣習だが、別の名前にもできる。

### 6.3 git push

**ローカルの変更をリモートリポジトリに送るコマンド。**

```bash
# ブランチをpush（-u でリモートブランチを追跡設定）
git push -u origin main

# 2回目以降（追跡設定済みなら省略できる）
git push

# 特定のブランチをpush
git push origin feature/add-login
```

`-u`（`--set-upstream`）は「このブランチのpush先をoriginのmainに設定する」オプション。一度設定すると、以降は `git push` だけで同じ場所にpushできる。

### 6.4 git pull と git fetch

**リモートの変更をローカルに取り込む：**

```bash
# fetch + merge を一括でやる（よく使う）
git pull origin main

# リモートの情報だけ取得（マージはしない）
git fetch origin

# fetchした内容を確認してからマージ
git fetch origin
git diff main origin/main   # 差分を確認
git merge origin/main       # 問題なければマージ
```

| コマンド | 動作 |
|---------|------|
| `git fetch` | リモートの情報をダウンロードするだけ（ローカルのコードは変更しない） |
| `git pull` | fetch + merge を一括実行（ローカルのコードが変わる） |

慎重に作業したい時は `fetch` → 差分確認 → `merge` の順が安全。

### 6.5 プルリクエスト（PR）の流れ

```
1. mainからブランチを切る
   git switch -c feature/add-login

2. 作業してコミットする
   git add .
   git commit -m "feat: ログイン機能を追加"

3. GitHubにpushする
   git push -u origin feature/add-login

4. GitHubのWebUIでPull Requestを作成する
   - 「Compare & pull request」をクリック
   - タイトルと説明を書く
   - レビュアーを指定する

5. コードレビューを受ける
   - 指摘を受けたらブランチで修正してpush（PRに自動反映）

6. Approveされたらmainにマージする

7. マージ済みのブランチを削除する
   git branch -d feature/add-login
   git push origin --delete feature/add-login
```

---

## 7. .gitignore

### 7.1 .gitignoreとは

**Gitの管理対象から除外するファイル・フォルダを指定するファイル。**

プロジェクトルートに `.gitignore` というファイルを作って、除外パターンを書く。

### 7.2 除外すべきもの

| 種類 | 理由 |
|------|------|
| `node_modules/` | 巨大（数十万ファイル）。`npm install` で再生成できる |
| `.env` | APIキーやパスワードなど秘密情報が含まれる |
| `dist/`, `build/` | ビルド成果物。ソースから再生成できる |
| `.DS_Store` | macOSが自動生成する不要ファイル |
| `*.log` | ログファイル |

> **⚠️ 絶対にコミットしてはいけないもの**
> `.env` などの秘密情報を一度でもpushすると、後から削除しても履歴に残る。GitHubがスキャンしてAPIキーを検出し、サービス側に通知されることもある。最初から `.gitignore` に書いておく。

### 7.3 .gitignoreの書き方

```gitignore
# node_modulesフォルダを除外
node_modules/

# .envファイルを除外（.env.exampleは除外しない）
.env
.env.local
.env.*.local

# ビルド成果物
dist/
build/

# macOSのシステムファイル
.DS_Store

# ログファイル（すべての.logファイル）
*.log

# 特定のファイルだけ除外しない（! で除外から除外できる）
!src/example.log
```

### 7.4 Node.jsプロジェクト向けの基本設定

```gitignore
# 依存パッケージ
node_modules/

# 環境変数（秘密情報）
.env
.env.local

# ビルド成果物
dist/
build/
.next/

# キャッシュ
.cache/
.parcel-cache/

# ログ
npm-debug.log*
yarn-debug.log*
*.log

# エディタ設定
.vscode/
.idea/

# macOS
.DS_Store

# Windows
Thumbs.db
```

> **💡 テンプレートの活用**
> `.gitignore` のテンプレートは [gitignore.io](https://www.toptal.com/developers/gitignore) で言語やフレームワークを選ぶと自動生成できる。`npx gitignore node` で生成することもできる。

---

## 8. コンフリクトの解消

### 8.1 コンフリクトとは

**同じファイルの同じ箇所を2人が別々に変更した時に起きる衝突。** Gitが「どちらを採用すればいい？」と教えてくれる状態。

「壊れた」ではなく「判断を求められている」状態なので落ち着いて対処する。

### 8.2 コンフリクトマーカーの読み方

```
<<<<<<< HEAD
const title = "自分の変更";    ← 自分のブランチの変更
=======
const title = "相手の変更";    ← マージしようとしている変更
>>>>>>> feature/some-change
```

| マーカー | 意味 |
|---------|------|
| `<<<<<<< HEAD` | ここから下が「自分側の変更」 |
| `=======` | 区切り線 |
| `>>>>>>> ブランチ名` | ここより上が「相手側の変更」 |

### 8.3 コンフリクトの解消手順

```bash
# 1. マージを試みる（コンフリクトが発生）
git merge feature/some-change
# → CONFLICT (content): Merge conflict in src/index.js

# 2. コンフリクトしているファイルを確認
git status
# → both modified: src/index.js

# 3. ファイルを開いてコンフリクトマーカーを手動で解消する
# （自分の変更・相手の変更・両方残すの3択）
# マーカー（<<<<, ====, >>>>）をすべて削除する

# 4. 解消したファイルをステージング
git add src/index.js

# 5. マージコミットを作成
git commit
```

### 8.4 VS Codeでのコンフリクト解消

VS CodeはコンフリクトをGUIで表示してくれる。ボタンをクリックするだけで解消できる。

```
「Accept Current Change」   → 自分の変更を採用
「Accept Incoming Change」  → 相手の変更を採用
「Accept Both Changes」     → 両方残す（手動調整が必要な場合も）
「Compare Changes」         → 差分を並べて比較
```

コンフリクトの内容が複雑な場合は、相手の意図を確認してから解消する。独断で判断して相手の変更を消すのはNG。

---

## 9. 変更の取り消し

### 9.1 まだステージングしていない変更を取り消す

```bash
# 特定のファイルの変更を取り消す（作業ディレクトリに戻す）
git restore src/index.js

# すべての変更を取り消す
git restore .
```

> **⚠️ 注意：** `git restore` で取り消した変更は**元に戻せない**。本当に消していいか確認してから実行すること。

### 9.2 ステージングを取り消す（addをなかったことにする）

```bash
# 特定のファイルをステージングから外す
git restore --staged src/index.js

# すべてのファイルをステージングから外す
git restore --staged .
```

ファイルの変更は残ったまま、ステージングだけが取り消される。

### 9.3 コミットを取り消す

**方法1：git reset（コミット履歴ごと消す）**

```bash
# 直前のコミットを取り消す（変更は作業ディレクトリに残る）
git reset --soft HEAD~1

# 直前のコミットを取り消す（変更はステージングに残る）
git reset --mixed HEAD~1   # （デフォルト）

# 直前のコミットを取り消す（変更も消える）
git reset --hard HEAD~1
```

`HEAD~1` は「1つ前のコミット」の意味。`HEAD~2` は2つ前。

**方法2：git revert（コミットを打ち消す新しいコミットを作る）**

```bash
# 特定のコミットを打ち消す（履歴は残る）
git revert a3f5c21
```

| | git reset | git revert |
|--|-----------|------------|
| 履歴 | 消える | 残る |
| push後 | 使えない（チームに迷惑） | 使える（安全） |
| 向き | 自分だけで使う時 | チームで共有した履歴に使う時 |

**push後の取り消しは `git revert` を使う。** `git reset` をpush後に使うと履歴が書き換わり、他のメンバーが混乱する。

---

## 10. よくあるトラブルと対処法

### 10.1 pushが拒否された

```
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs to 'origin'
```

リモートに自分のpushしていない変更がある（他の人がpushした）。

```bash
# まずリモートの変更を取り込む
git pull origin main

# コンフリクトがあれば解消してコミット

# 再度push
git push origin main
```

### 10.2 detached HEAD状態になった

```
HEAD detached at a3f5c21
```

ブランチではなく特定のコミットを直接チェックアウトしている状態。この状態でコミットしても、ブランチに記録されない。

```bash
# 元のブランチに戻る
git switch main

# または、今の状態から新しいブランチを作る
git switch -c new-branch-name
```

### 10.3 間違ったファイルをgit addした

```bash
# 特定のファイルをステージングから外す
git restore --staged 間違えたファイル
```

### 10.4 コミットメッセージを間違えた（push前）

```bash
# 直前のコミットメッセージを修正
git commit --amend -m "正しいメッセージ"
```

### 10.5 間違ったブランチで作業してしまった

```bash
# 今の変更をstashで退避
git stash

# 正しいブランチに切り替え
git switch correct-branch

# 退避した変更を復元
git stash pop
```

### 10.6 git pullしたら大量のコンフリクトが出た

```bash
# マージを中止して元の状態に戻す
git merge --abort

# または pullを中止
git rebase --abort

# 落ち着いて状況を確認してから再試行
git status
```

---

## 11. 演習問題

### 演習1：ローカルリポジトリの基本操作

新しいプロジェクトをGitで管理しよう。

**手順：**
1. 新しいフォルダを作って `git init` する
2. `index.js` を作成してコードを書く
3. `git add` と `git commit` で変更を記録する
4. `index.js` を修正して再度コミットする
5. `git log --oneline` でコミット履歴を確認する
6. `git diff HEAD~1 HEAD` で最新と1つ前のコミットの差分を確認する

---

### 演習2：ブランチを使った機能開発

ブランチを切って機能を追加し、mainにマージしよう。

**手順：**
1. `main` ブランチで `app.js` を作成してコミットする
2. `feature/greeting` ブランチを作成して切り替える
3. `app.js` に挨拶機能を追加してコミットする
4. `main` に戻り `feature/greeting` をマージする
5. `git log --oneline --graph` でブランチの分岐・統合を確認する

---

### 演習3：GitHubへのpush・pull

GitHubと連携してリモートリポジトリを使おう。

**手順：**
1. GitHubで新しいリポジトリを作成する（Private推奨）
2. 演習1で作ったローカルリポジトリに `remote add` する
3. `git push -u origin main` でpushする
4. GitHubのWebUIでファイルが表示されることを確認する
5. GitHubのWebUIから直接 `README.md` を作成してコミットする
6. ローカルで `git pull` してリモートの変更を取り込む

---

### 演習4：コンフリクトを体験・解消する

意図的にコンフリクトを起こして解消を練習しよう。

**手順：**
1. `main` で `greeting.js` を作成し `const msg = "Hello";` と書いてコミットする
2. `feature/a` ブランチを作り `const msg = "こんにちは";` に変更してコミットする
3. `main` に戻り `const msg = "Bonjour";` に変更してコミットする
4. `git merge feature/a` を実行してコンフリクトを発生させる
5. コンフリクトマーカーを確認し、適切な内容に解消する
6. `git add` と `git commit` で解消を完了する

---

## 12. 理解度チェックリスト

### 基本概念

- [ ] GitとGitHubの違いを説明できる
- [ ] ローカルリポジトリとリモートリポジトリの役割を説明できる
- [ ] 作業ディレクトリ・ステージングエリア・リポジトリの3つの状態を説明できる
- [ ] コミットが「スナップショット」であることを理解している

### 基本操作

- [ ] `git init` で新しいリポジトリを作成できる
- [ ] `git status` で現在の状態を確認できる
- [ ] `git add` でステージングできる
- [ ] `git commit -m` でコミットできる
- [ ] `git log --oneline` でコミット履歴を確認できる
- [ ] `git diff` で変更の差分を確認できる

### ブランチ

- [ ] ブランチを作成・切り替えできる（`git switch -c`）
- [ ] `git merge` でブランチをマージできる
- [ ] コンフリクトを落ち着いて解消できる
- [ ] 使い終わったブランチを削除できる

### リモートリポジトリ

- [ ] `git clone` でリポジトリを取得できる
- [ ] `git push` でリモートに送れる
- [ ] `git pull` でリモートの変更を取り込める
- [ ] `git remote -v` でリモートの設定を確認できる

### 実務的なスキル

- [ ] `.gitignore` を適切に設定できる（`node_modules/`、`.env` は必ず除外）
- [ ] Conventional Commitsの形式でコミットメッセージを書ける
- [ ] GitHub FlowでPRを出す流れを理解している
- [ ] push後は `git reset` ではなく `git revert` を使う理由を説明できる
- [ ] `git stash` で変更を一時退避できる
