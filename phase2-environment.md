# Phase 2: 開発環境構築

> **ゴール：ターミナル操作に慣れ、JavaScript開発に必要な環境を整える**
> **期間目安：1〜2週間（週数時間ペース）**

---

## 目次

1. [なぜ環境構築が必要か](#1-なぜ環境構築が必要か)
2. [ターミナルの準備](#2-ターミナルの準備)
3. [基本的なコマンド操作](#3-基本的なコマンド操作)
4. [Node.js のインストール](#4-nodejs-のインストール)
5. [VS Code とターミナルの連携](#5-vs-code-とターミナルの連携)
6. [Live Server で開発サーバーを動かす](#6-live-server-で開発サーバーを動かす)
7. [Git の導入](#7-git-の導入)
8. [AI活用：環境構築のトラブルシューティング](#8-ai活用環境構築のトラブルシューティング)
9. [演習問題](#9-演習問題)
10. [理解度チェックリスト](#10-理解度チェックリスト)

---

> **このPhaseは「地味だけど超重要」**
> 環境構築はコードを書く作業ではないが、ここが整っていないとPhase 3以降で必ず詰まる。逆に、一度整えてしまえばあとは快適。料理で言えば「キッチンの準備」にあたる。包丁もまな板もない状態では、どんなレシピを知っていても料理はできない。

---

## 1. なぜ環境構築が必要か

Phase 1まではHTMLファイルをブラウザで直接開く（ダブルクリックで開く）だけでよかった。Phase 3以降では以下のように状況が変わる。

| やりたいこと | なぜ環境が必要か |
|---|---|
| JavaScriptのファイル分割（`import/export`） | `file://` プロトコルではES Modulesが動かない |
| 外部APIからデータ取得（`fetch`） | `file://` だとCORSエラーになることがある |
| React開発（Phase 4） | Node.jsとnpmが必須 |
| チーム開発（Phase 6） | Gitが必須 |
| ターミナルからのツール実行 | コマンドライン操作が前提 |

Phase 1の `file://` の世界から `http://` の世界に移行するための準備、それがこのPhase。

---

## 2. ターミナルの準備

ターミナル（コマンドライン）は、マウスでクリックする代わりにキーボードで文字を打ってPCを操作するツール。最初は取っつきにくいが、開発では避けて通れない。

### 2.1 Linuxとは

Web開発の環境構築で何度も出てくる **Linux**（リナックス）について、先に押さえておこう。

**Linux** は、WindowsやmacOSと同じ **OS（オペレーティングシステム）** の一種。PCの基盤となるソフトウェアで、ファイル管理やプログラムの実行などを担当する。

| OS | 特徴 |
|-----|------|
| Windows | 一般ユーザー向け。オフィスやゲームで広く使われる |
| macOS | Apple製。デザインや開発で人気 |
| Linux | 無料で公開されている。**Webサーバーの大半がLinuxで動いている** |

Linuxが開発で重要な理由：

- **Webサーバーの90%以上がLinux**で動いている。つまり、自分が作ったアプリも最終的にはLinux上で動く
- 開発ツールやライブラリの多くが**Linux/Mac向けに作られている**。ネット上の技術記事もLinux/Mac前提のものが多い
- **無料かつオープンソース**なので、誰でも自由に使える

LinuxにはUbuntu、Debian、CentOSなどいくつかの種類（**ディストリビューション**と呼ぶ）がある。このロードマップでは最も初心者向けの **Ubuntu** を使う。

> Macは中身がLinuxに近い仕組み（Unix系）で動いているので、開発用コマンドがほぼそのまま使える。WindowsはLinuxとは仕組みが違うので、WSLでLinux環境を用意する必要がある。

### 2.2 Windows の場合：WSLのセットアップ

Windowsには標準で「コマンドプロンプト」や「PowerShell」があるが、Web開発ではLinux環境の方が圧倒的に便利。**WSL（Windows Subsystem for Linux）** を使うと、Windows上でLinuxが動く。

**WSLのインストール手順：**

1. **管理者としてPowerShellを開く**
   - スタートメニューで「PowerShell」と検索
   - 「管理者として実行」をクリック

2. **WSLをインストールする**
   ```
   wsl --install
   ```
   これだけでWSLとUbuntu（Linuxの一種）がインストールされる。

3. **PCを再起動する**

4. **Ubuntuを起動する**
   - スタートメニューから「Ubuntu」を検索して起動
   - 初回はユーザー名とパスワードの設定を求められる
   - パスワードは入力しても画面に表示されないが、ちゃんと入力されている（セキュリティのため）

5. **動作確認**
   ```bash
   cat /etc/os-release
   ```
   Ubuntuのバージョン情報が表示されればOK。

> **💡 WSLとは？**
> 簡単に言うと「Windows上で動くLinux」。Webの世界では、サーバーの多くがLinuxで動いている。WSLを使えば、実際のサーバーに近い環境で開発の練習ができる。ネットの情報やツールもLinux/Mac前提のものが多いので、WSLを使う方が圧倒的にハマりにくい。

### 2.3 Mac の場合：ターミナルを開く

Macは標準の**ターミナル**がそのまま使える。追加のインストールは不要。

**ターミナルの開き方：**

1. Spotlight検索（`Cmd + Space`）で「ターミナル」と入力して起動
2. または「アプリケーション → ユーティリティ → ターミナル」

**Homebrewのインストール（推奨）：**

Homebrewは、Macにソフトウェアを簡単にインストールするためのツール。この後のNode.jsやGitのインストールに使う。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

インストール後、ターミナルに表示される指示に従って `PATH` の設定を行う（指示をそのままコピペすればOK）。

確認：
```bash
brew --version
```
バージョンが表示されれば成功。

---

## 3. 基本的なコマンド操作

GUIでマウスを使ってやっていたことを、コマンド（文字）で行う。最初はこの基本コマンドだけ覚えれば十分。

### 3.1 最低限のコマンド

| コマンド | 意味 | 例 |
|---------|------|-----|
| `pwd` | 今いる場所を表示 | `pwd` → `/home/tanaka` |
| `ls` | ファイル一覧を表示 | `ls` |
| `cd` | フォルダを移動 | `cd Documents` |
| `mkdir` | フォルダを作成 | `mkdir web-study` |
| `touch` | 空のファイルを作成 | `touch index.html` |
| `rm` | ファイルを削除 | `rm memo.txt` |
| `cp` | ファイルをコピー | `cp index.html backup.html` |
| `mv` | ファイルを移動/名前変更 | `mv old.txt new.txt` |
| `cat` | ファイルの中身を表示 | `cat index.html` |
| `clear` | 画面をきれいにする | `clear` |

### 3.2 パスの読み方

```
/home/tanaka/web-study/phase2/index.html
```

`/` でフォルダを区切る。左から順に「深い階層」に入っていく。Phase 0で学んだファイルパスと同じ概念。

**相対パスと絶対パス：**

```bash
# 絶対パス：/（ルート）から始まるフルパス
cd /home/tanaka/web-study

# 相対パス：今いる場所からの道順
cd web-study          # 今いるフォルダの中の web-study に移動
cd ..                 # 1つ上のフォルダに戻る
cd ../phase1          # 1つ上に戻ってから phase1 に入る
```

### 3.3 Tab補完

ファイル名やフォルダ名を途中まで打って `Tab` キーを押すと、残りが自動で補完される。全部手打ちする必要はない。

```bash
cd Doc  # ここでTabキーを押す → cd Documents/ と補完される
```

候補が複数ある場合は `Tab` を2回押すと一覧が出る。これを使うだけでタイピングのミスが激減する。

### 3.4 コマンド実行の練習

```bash
# 今いる場所を確認
pwd

# ホームディレクトリにいることを確認して、学習用フォルダを作る
mkdir -p web-study/phase2/practice

# 作ったフォルダに移動
cd web-study/phase2/practice

# 空のファイルを作る
touch index.html script.js

# ファイルができたか確認
ls
```

> **⚠ `rm` は慎重に**
> `rm` で消したファイルはゴミ箱に入らず、完全に消える。特に `rm -rf`（フォルダごと強制削除）は取り返しがつかないので、慣れるまでは `ls` で確認してから消すこと。

---

## 4. Node.js のインストール

### 4.1 Node.js とは

**Node.js** は、ブラウザの外でJavaScriptを動かすための実行環境。Phase 4（React）以降で必須になる。

- Phase 3（JavaScript基礎）の段階でも、ローカルサーバーやパッケージ管理に使えるので、ここで入れておく
- **npm**（Node Package Manager）という「他の人が作った便利ツールをインストールする仕組み」が一緒についてくる

### 4.2 nvm を使ったインストール（推奨）

Node.jsのバージョンを管理する **nvm** (Node Version Manager) を使う。直接インストールするより、後からバージョンの切り替えが簡単にできるのでおすすめ。

**Windows（WSL）/ Mac 共通：**

```bash
# nvmをインストール
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

インストール後、**ターミナルを一度閉じて開き直す**（重要）。

```bash
# nvmが入ったか確認
nvm --version

# Node.jsの最新LTS（安定版）をインストール
nvm install --lts

# インストールされたか確認
node --version
npm --version
```

`node` と `npm` の両方でバージョンが表示されれば成功。

> **💡 LTSとは？**
> Long Term Support（長期サポート版）の略。安定していて、仕事で使うならこれを選ぶ。最新機能を試したい場合は `nvm install node` で最新版も入れられるが、学習中はLTSで十分。

### 4.3 動作確認

Node.jsが入ったら、ターミナルから直接JavaScriptを実行してみよう。

```bash
# Node.jsの対話モード（REPL）を起動
node
```

```
> 1 + 2
3
> "hello".toUpperCase()
'HELLO'
> console.log("Node.jsで動いています！")
Node.jsで動いています！
> .exit
```

`.exit` で抜けられる。Phase 3ではブラウザ上でJavaScriptを動かすが、Node.jsでもJavaScriptが動くということだけ知っておこう。

---

## 5. VS Code とターミナルの連携

### 5.1 VS Code 内蔵ターミナル

VS Codeにはターミナルが内蔵されている。別のウィンドウでターミナルを開く必要がない。

**開き方：**
- `Ctrl + `` `（バッククォート）（Windows/Linux）
- `` Cmd + ` ``（Mac）
- またはメニューから「ターミナル → 新しいターミナル」

エディタの下半分にターミナルが表示される。ここでコマンドを実行できる。

### 5.2 Windows（WSL）の場合の設定

VS CodeでWSLを快適に使うために、**WSL拡張機能**を入れる。

1. VS Codeの拡張機能検索で「WSL」と入力
2. Microsoft製の「WSL」をインストール
3. VS Codeの左下に `><` のようなアイコンが出る → クリックして「WSLへの接続」を選ぶ

これで、VS Code上のターミナルがWSL（Ubuntu）に接続され、ファイル編集もWSL上のファイルを直接扱えるようになる。

> **⚠ ファイルの保存場所に注意（Windows）**
> WSLを使う場合、ファイルはWSL側（`/home/ユーザー名/` 以下）に置く。Windows側（`/mnt/c/Users/...`）のファイルも扱えるが、動作が遅くなることがある。学習用フォルダはWSL側に作ろう。

### 5.3 フォルダをVS Codeで開く

ターミナルから直接VS Codeでフォルダを開ける。

```bash
# 学習用フォルダに移動
cd ~/web-study/phase2/practice

# VS Codeで現在のフォルダを開く
code .
```

`code .` の `.` は「今いるフォルダ」という意味。これを覚えると、ターミナルからVS Codeの起動がスムーズになる。

---

## 6. Live Server で開発サーバーを動かす

### 6.1 なぜ開発サーバーが必要か

Phase 1ではHTMLファイルをダブルクリックで開いていた。このときブラウザのURLは `file:///...` で始まっていたはず。

Phase 3以降では `http://` で始まるURLで開発する必要がある。

| | `file://` | `http://`（開発サーバー） |
|---|---|---|
| 仕組み | ファイルを直接読むだけ | サーバーを経由してファイルを返す |
| HTML/CSS | 動く | 動く |
| `<script src="...">` | 動く | 動く |
| ES Modules（`import/export`） | **動かない** | 動く |
| fetch API | **エラーになることがある** | 動く |
| ライブリロード | なし | あり |

> **💡 「サーバー」と言ってもインターネット上のものではない。** 自分のPC内だけで動く「ローカルサーバー」なので、何かを公開してしまう心配はない。

### 6.2 Live Server 拡張機能のインストール

VS Codeに **Live Server** という拡張機能を入れる。

**インストール手順：**

1. VS Codeの左サイドバーから拡張機能アイコン（四角が4つ）をクリック
2. 検索バーに「Live Server」と入力
3. **Ritwick Dey** 作の「Live Server」を見つけて「Install」をクリック

インストール後、VS Codeの右下に「**Go Live**」というボタンが表示される。

### 6.3 Live Server の使い方

1. VS Codeで `index.html` を開いた状態にする
2. 右下の「**Go Live**」をクリック（または `index.html` を右クリック →「Open with Live Server」）
3. ブラウザが自動で開き `http://127.0.0.1:5500/` でページが表示される
4. ファイルを保存するたびに、ブラウザが自動でリロードされる（ライブリロード）

「保存 → ブラウザに切り替え → リロード」の手間がなくなるだけでも、開発効率が大きく上がる。

---

## 7. Git の導入

### 7.1 Git とは

**Git** はファイルの変更履歴を管理するツール。「いつ、誰が、何を変えたか」を記録できる。

今の段階では深く学ぶ必要はないが、Phase 6（実務準備）で本格的に使うので、ここでインストールと初期設定だけやっておく。

### 7.2 インストール

**Windows（WSL）：**
```bash
sudo apt update && sudo apt install -y git
```

> **💡 `sudo` とは？**
> `sudo`（スードゥ）は「管理者権限でコマンドを実行する」という意味。ソフトウェアのインストールなど、システムに影響する操作は管理者権限が必要。実行するとパスワードの入力を求められる（WSL初回セットアップ時に設定したパスワード）。パスワードは入力しても画面に表示されないが、ちゃんと入力されている。

**Mac：**
```bash
# Xcodeのコマンドラインツール経由でインストール（初回のみ）
git --version
# 「コマンドラインデベロッパーツールが必要です」と出たらインストールする
```

または Homebrew 経由：
```bash
brew install git
```

**確認：**
```bash
git --version
```

### 7.3 初期設定

名前とメールアドレスだけ設定する。これがファイルの変更履歴に記録される。

```bash
git config --global user.name "自分の名前"
git config --global user.email "自分のメールアドレス"
```

例：
```bash
git config --global user.name "Tanaka Taro"
git config --global user.email "tanaka@example.com"
```

設定できたか確認：
```bash
git config --global --list
```

Git自体の使い方（commit, push, branchなど）はPhase 6で詳しくやる。今は「入っていればOK」の状態でよい。

---

## 8. AI活用：環境構築のトラブルシューティング

環境構築は「手順通りにやったのに動かない」が最も頻発する工程。原因もPCの環境によってバラバラで、メンターでも即答できないことがある。ここでAIが役に立つ。

### 8.1 環境構築でAIが特に有効な場面

- **エラーメッセージの解読**：環境構築のエラーは英語で長文なことが多い。AIに丸ごと貼って「何が原因か」を聞く
- **自分のOSに合った手順の確認**：「Windows 11のWSLでNode.jsをインストールする手順を教えて」のように具体的に聞く
- **コマンドの意味を聞く**：「`curl -o- https://... | bash` このコマンドは何をしている？安全？」

### 8.2 質問テンプレート

```
【OS】Windows 11 (WSL Ubuntu 24.04) / macOS Sequoia
【やろうとしたこと】nvmを使ってNode.jsをインストールしたい
【実行したコマンド】curl -o- https://... | bash
【出たエラー】（エラーメッセージを貼る）
【試したこと】ターミナルを再起動した → 変わらず
```

### 8.3 注意点

- 環境構築の手順はOSやバージョンで変わるため、**AIの回答が古い場合がある**。回答に含まれるバージョン番号が最新かどうかは自分でも確認する
- 「手順通りにやったのに動かない」場合、**コマンドをコピペする時に余計な空白や改行が入っていないか**確認する（よくある原因）
- AIが示した手順がうまくいかない場合、**エラーの全文を再度AIに投げる**のが最短ルート

---

## 9. 演習問題

### 演習1：ターミナルでフォルダ構成を作る

以下のフォルダ構成をターミナルの **コマンドだけ** で作ろう（GUIのファイルマネージャーは使わない）。

```
web-study/
└── phase3/
    ├── practice/
    │   ├── index.html
    │   └── script.js
    ├── todo/
    ├── api-fetch/
    └── quiz/
```

**やること：**
1. `mkdir` でフォルダを作る（`-p` オプションで一気に深い階層まで作れる）
2. `touch` でファイルを作る
3. `ls` で確認する

---

### 演習2：環境の動作確認

以下の項目がすべて動くことを確認しよう。

1. **ターミナル**で `node --version` と `npm --version` を実行してバージョンが表示される
2. **VS Code**のターミナル（内蔵）からも同じコマンドが動く
3. `practice/index.html` に以下を書く：

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>環境構築テスト</title>
</head>
<body>
  <h1>環境構築テスト</h1>
  <p id="output">ここに出力されます</p>
  <script src="script.js"></script>
</body>
</html>
```

4. `practice/script.js` に以下を書く：

```javascript
console.log("JavaScriptが動いています！");

const output = document.querySelector("#output");
output.textContent = "JavaScriptから書き換えました！";
```

5. **Live Server**で起動して、ブラウザに「JavaScriptから書き換えました！」と表示されることを確認
6. DevToolsのConsoleに「JavaScriptが動いています！」が出ていることを確認
7. `script.js` を編集して保存 → ブラウザが**自動でリロード**されることを確認

---

### 演習3：Git の動作確認

```bash
# web-study フォルダに移動
cd ~/web-study

# Gitリポジトリを初期化
git init

# 状態を確認
git status

# ファイルを追加してコミット
git add .
git commit -m "最初のコミット"

# 履歴を確認
git log --oneline
```

コミットメッセージ付きの履歴が表示されればOK。Gitの詳しい使い方はPhase 6で学ぶ。

---

## 10. 理解度チェックリスト

### ターミナル

- [ ] ターミナル（WSLまたはMacのターミナル）を起動できる
- [ ] `pwd` で今いる場所を確認できる
- [ ] `cd` でフォルダを移動できる（`..` で上に戻ることも含む）
- [ ] `ls` でファイル一覧を確認できる
- [ ] `mkdir` でフォルダを作成できる
- [ ] `touch` でファイルを作成できる
- [ ] Tabキーで補完ができることを知っている

### Node.js / npm

- [ ] `node --version` でバージョンが表示される
- [ ] `npm --version` でバージョンが表示される
- [ ] Node.jsのREPL（`node` コマンド）でJavaScriptを実行して `.exit` で抜けられる

### VS Code

- [ ] VS Codeの内蔵ターミナルを開ける
- [ ] `code .` でカレントフォルダをVS Codeで開ける
- [ ] Live Server拡張機能がインストールされている
- [ ] Live Serverで `index.html` を開いてブラウザに表示できる
- [ ] ファイル保存時にライブリロードされることを確認した
- [ ] （Windowsの場合）WSL拡張機能がインストールされていて、WSLに接続できる

### Git

- [ ] `git --version` でバージョンが表示される
- [ ] `git config` で名前とメールアドレスが設定されている
- [ ] `git init` → `git add` → `git commit` の流れを実行できた

### `file://` と `http://`

- [ ] `file://` と `http://` の違いをざっくり説明できる
- [ ] なぜ開発サーバー（Live Server）を使う必要があるか説明できる

---

## 次のステップ

チェックリストが全部埋まったら、**Phase 3: JavaScript基礎** に進もう。

環境構築でうまくいかなかった部分があれば、この時点で解決しておくこと。Phase 3以降は「環境が動いている前提」で進むので、ここで放置すると後で必ずつまずく。
