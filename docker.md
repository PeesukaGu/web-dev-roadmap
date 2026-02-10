# Phase 6 補足: Docker入門

> **ゴール：Dockerの基本概念を理解し、開発環境をコンテナで構築・共有できるようになる**
> **位置づけ：Phase 6（実務準備）の補足ドキュメント**
> **前提：Phase 2（ターミナル操作）、Phase 5（バックエンド基礎）を修了済み**

---

## 目次

1. [Dockerとは](#1-dockerとは)
2. [なぜDockerが必要か](#2-なぜdockerが必要か)
3. [Dockerの基本概念](#3-dockerの基本概念)
4. [Dockerのインストール](#4-dockerのインストール)
5. [基本コマンド](#5-基本コマンド)
6. [Dockerfileの書き方](#6-dockerfileの書き方)
7. [Docker Compose](#7-docker-compose)
8. [開発環境でのDocker活用](#8-開発環境でのdocker活用)
9. [よくあるトラブルと対処法](#9-よくあるトラブルと対処法)
10. [演習問題](#10-演習問題)
11. [理解度チェックリスト](#11-理解度チェックリスト)

---

## 1. Dockerとは

**アプリケーションを「コンテナ」という箱に入れて、どこでも同じように動かせる**ツール。

Phase 2で開発環境を構築した時、「手順通りにやったのに動かない」を経験したはず。原因の多くは「人によってPCの設定が違う」こと。Dockerを使えば、その問題がなくなる。

> **雑学ポイント：** Dockerは2013年にSolomon Hykesがフランスのスタートアップ「dotCloud」で開発した。元々はPaaS（Platform as a Service）を提供する会社だったが、内部ツールとして作ったDockerが爆発的に普及し、会社名をDocker Inc.に変更した。ロゴのクジラ（Moby Dock）が荷物（コンテナ）を背中に載せているデザインは、「アプリを載せて運ぶ」というDockerの役割をそのまま表している。

---

## 2. なぜDockerが必要か

### 2.1 「自分のPCでは動くのに」問題

チーム開発で最もよく起きるトラブル：

```
Aさん：「このアプリ、手元では動くよ？」
Bさん：「こっちではエラーになるんだけど……」
原因  ：Node.jsのバージョンが違った / OSが違った / 依存ライブラリが足りなかった
```

Dockerを使えば、**全員が同じ環境**でアプリを動かせる。「自分のPCでは動く」が消える。

### 2.2 Docker以前の方法との比較

| 方法 | 仕組み | 問題点 |
|------|--------|--------|
| 手順書を配る | 「Node.js v20を入れて、npmで〇〇を入れて…」 | 手順書通りにやっても環境差異で動かないことがある |
| 仮想マシン（VM） | PC上にもう1台のPCをまるごと再現する | 起動が遅い、ディスクを大量に消費する（数十GB） |
| **Docker** | **アプリに必要な部分だけを軽量にパッケージ化する** | **起動が速い、軽量（数十MB〜数百MB）** |

### 2.3 Dockerが使われる場面

| 場面 | 使い方 |
|------|--------|
| 開発環境の統一 | チーム全員が同じ環境でアプリを動かす |
| データベースの起動 | PostgreSQLやMySQLをインストールなしで使う |
| テスト環境 | CI/CDでテストを実行する環境を統一する |
| 本番デプロイ | アプリをコンテナとしてサーバーに配置する |

---

## 3. Dockerの基本概念

Dockerには3つの重要な概念がある。

### 3.1 イメージ（Image）

**コンテナの「設計図」**。「どのOS上で、何がインストールされていて、どんなファイルが入っているか」を定義したもの。

料理で例えると**レシピ**。レシピ自体は食べ物ではないが、レシピがあれば誰でも同じ料理を作れる。

```
イメージの例：
- node:20       → Node.js v20が入ったLinux環境
- postgres:16   → PostgreSQL v16が入ったLinux環境
- nginx:latest  → Nginx（Webサーバー）が入ったLinux環境
```

### 3.2 コンテナ（Container）

**イメージから作られた「実行中の環境」**。イメージが設計図なら、コンテナは設計図から実際に建てた建物。

1つのイメージから何個でもコンテナを作れる。コンテナを消しても、イメージは残る。

```
イメージ：node:20
  │
  ├── コンテナA（フロントエンド開発用）
  ├── コンテナB（バックエンド開発用）
  └── コンテナC（テスト実行用）
```

### 3.3 Dockerfile

**イメージの作り方を書いたファイル**。「このOSをベースに、このパッケージを入れて、このファイルをコピーして、このコマンドで起動する」を順番に書く。

```dockerfile
# Node.js v20のイメージをベースにする
FROM node:20

# コンテナ内の作業ディレクトリを設定
WORKDIR /app

# package.jsonをコピーして依存パッケージをインストール
COPY package*.json ./
RUN npm install

# アプリのソースコードをコピー
COPY . .

# ポート3000を公開
EXPOSE 3000

# アプリを起動するコマンド
CMD ["node", "server.js"]
```

### 3.4 3つの関係まとめ

```
Dockerfile（レシピの書き方）
    │
    │  docker build（イメージを作成）
    ▼
イメージ（レシピ）
    │
    │  docker run（コンテナを起動）
    ▼
コンテナ（実際に動いている環境）
```

---

## 4. Dockerのインストール

### 4.1 Docker Desktopのインストール

| OS | 方法 |
|----|------|
| Windows | Docker Desktop for Windowsをインストール。WSL 2バックエンドを使用する |
| Mac | Docker Desktop for Macをインストール |
| Linux | Docker Engineをインストール（Docker Desktopも利用可能） |

Docker Desktopをインストールすると、`docker` コマンドがターミナルで使えるようになる。

### 4.2 動作確認

```bash
docker --version
# → Docker version 27.x.x, build xxxxx

docker run hello-world
# → Hello from Docker! と表示されれば成功
```

`docker run hello-world` は「hello-worldイメージからコンテナを作って実行する」コマンド。初回実行時はイメージのダウンロードが行われる。

---

## 5. 基本コマンド

### 5.1 コンテナの操作

```bash
# コンテナを起動（イメージからコンテナを作成して開始）
docker run nginx

# バックグラウンドで起動（-d = detach）
docker run -d nginx

# 名前をつけて起動（管理しやすくなる）
docker run -d --name my-nginx nginx

# 起動中のコンテナ一覧
docker ps

# 停止中も含めた全コンテナ一覧
docker ps -a

# コンテナを停止
docker stop my-nginx

# コンテナを削除
docker rm my-nginx

# コンテナの中に入る（デバッグ用）
docker exec -it my-nginx bash
```

### 5.2 イメージの操作

```bash
# イメージの一覧
docker images

# イメージのダウンロード
docker pull node:20

# イメージの削除
docker rmi node:20

# Dockerfileからイメージをビルド
docker build -t my-app .
```

`docker build -t my-app .` の `-t my-app` は「このイメージに `my-app` という名前（タグ）をつける」、`.` は「今いるディレクトリのDockerfileを使う」という意味。

### 5.3 ポートの公開

コンテナの中で動いているサーバーに、ホスト（自分のPC）からアクセスするにはポートの設定が必要。

```bash
# ホストの8080番ポート → コンテナの80番ポートに転送
docker run -d -p 8080:80 nginx
```

```
ブラウザ → http://localhost:8080
                 │
                 ▼
         ホストのポート8080
                 │
                 ▼ （-p 8080:80 の設定で転送）
         コンテナのポート80
                 │
                 ▼
         Nginx（コンテナ内のWebサーバー）
```

### 5.4 ボリューム（データの永続化）

コンテナは削除するとデータも消える。データを残したい場合は**ボリューム**を使う。

```bash
# ホストのフォルダをコンテナにマウント
docker run -d -v $(pwd)/data:/app/data my-app

# 名前付きボリュームを作成して使う
docker volume create my-data
docker run -d -v my-data:/app/data my-app
```

`-v ホスト側:コンテナ側` で、ホストのフォルダとコンテナのフォルダを連結する。コンテナを削除してもホスト側のデータは残る。

---

## 6. Dockerfileの書き方

### 6.1 基本的なDockerfile

Phase 5で作ったExpressアプリをDocker化する例：

```dockerfile
# ベースイメージ：Node.js v20
FROM node:20

# 作業ディレクトリを設定
WORKDIR /app

# 依存パッケージの定義ファイルをコピー
COPY package.json package-lock.json ./

# 依存パッケージをインストール
RUN npm install

# アプリのソースコードをコピー
COPY . .

# Prismaのクライアントを生成
RUN npx prisma generate

# ポート3000を公開
EXPOSE 3000

# アプリを起動
CMD ["node", "server.js"]
```

### 6.2 主要な命令

| 命令 | 意味 | 例 |
|------|------|-----|
| `FROM` | ベースイメージの指定 | `FROM node:20` |
| `WORKDIR` | 作業ディレクトリの設定 | `WORKDIR /app` |
| `COPY` | ファイルをコンテナにコピー | `COPY . .` |
| `RUN` | ビルド時にコマンドを実行 | `RUN npm install` |
| `EXPOSE` | 公開するポートを宣言 | `EXPOSE 3000` |
| `CMD` | コンテナ起動時に実行するコマンド | `CMD ["node", "server.js"]` |
| `ENV` | 環境変数の設定 | `ENV NODE_ENV=production` |

### 6.3 .dockerignore

Dockerイメージに含めたくないファイルを指定する。`.gitignore` のDocker版。

```
# .dockerignore
node_modules
.env
.git
*.md
```

`node_modules` は `RUN npm install` でコンテナ内に新しく作られるため、ホストの `node_modules` をコピーする必要はない。むしろコピーするとイメージが無駄に大きくなる。

### 6.4 ビルドと実行

```bash
# イメージのビルド
docker build -t my-express-app .

# コンテナの起動
docker run -d -p 3000:3000 --name my-app my-express-app

# ブラウザで確認
# http://localhost:3000 にアクセス
```

---

## 7. Docker Compose

### 7.1 Docker Composeとは

複数のコンテナをまとめて管理するツール。実際のWebアプリは「フロントエンド + バックエンド + データベース」のように複数のサービスで構成される。これを1つのファイルで定義して、1コマンドで起動・停止できる。

> **雑学ポイント：** Docker Composeは元々「Fig」という名前の別プロジェクトだった。Docker社がFigを買収して公式ツールとして取り込んだ。初期は `docker-compose` という別コマンドだったが、現在は `docker compose`（ハイフンなし）としてDockerに統合されている。古い記事やチュートリアルでは `docker-compose` と書かれていることがあるが、どちらでも動く。

### 7.2 compose.yamlの基本

Phase 5で作ったExpressアプリ + PostgreSQLの構成例：

```yaml
# compose.yaml
services:
  # バックエンド（Express）
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
      - NODE_ENV=development
    depends_on:
      - db
    volumes:
      - .:/app
      - /app/node_modules

  # データベース（PostgreSQL）
  db:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

### 7.3 compose.yamlの読み方

```yaml
services:        # 起動するコンテナ（サービス）の一覧
  app:           # サービス名（自由に決められる）
    build: .     # Dockerfileの場所（今のディレクトリ）
    ports:       # ポートの設定（ホスト:コンテナ）
    environment: # 環境変数
    depends_on:  # このサービスより先に起動するサービス
    volumes:     # ボリュームのマウント設定

  db:
    image: postgres:16  # 既存のイメージを使う場合はimageを指定

volumes:         # 名前付きボリュームの定義
  db-data:       # PostgreSQLのデータを永続化するためのボリューム
```

### 7.4 基本コマンド

```bash
# 全サービスをビルド＆起動
docker compose up

# バックグラウンドで起動
docker compose up -d

# ログを確認
docker compose logs

# 特定サービスのログを追跡
docker compose logs -f app

# 全サービスを停止
docker compose down

# ボリュームも含めて全削除（DBデータも消える）
docker compose down -v

# イメージを再ビルドして起動（コードを変更した後）
docker compose up --build
```

### 7.5 サービス間の通信

Docker Compose内のサービスは、**サービス名でお互いにアクセスできる**。

```yaml
# compose.yaml内で db というサービス名にした場合
environment:
  - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
#                                               ^^
#                                    サービス名がホスト名になる
```

`localhost` ではなく、compose.yamlで定義した**サービス名**を使う。これはDocker Composeが内部的にネットワークを作り、サービス名をDNSとして解決してくれるため。

---

## 8. 開発環境でのDocker活用

### 8.1 開発用と本番用の使い分け

開発時は「コードの変更がすぐ反映される」ことが重要。本番時は「軽量で安全」なことが重要。

**開発用の工夫：**

```yaml
# compose.yaml（開発用）
services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/app              # ホストのコードをコンテナにマウント
      - /app/node_modules   # node_modulesはコンテナのものを使う
    command: npx nodemon server.js  # ファイル変更を検知して自動再起動
```

`volumes` でホストのコードをマウントすると、ホスト側でファイルを編集するだけでコンテナ内に反映される。さらに `nodemon` を使えば、変更を検知してサーバーが自動再起動する。

### 8.2 データベースだけDockerで動かす

「アプリ自体はホストで直接動かすけど、データベースだけDockerで動かす」というパターンも実務では多い。PostgreSQLやMySQLをPCにインストールしなくて済む。

```yaml
# compose.yaml
services:
  db:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

```bash
# DBだけ起動
docker compose up -d db

# アプリはホストで直接起動
node server.js
```

この場合、アプリの `DATABASE_URL` は `postgresql://postgres:password@localhost:5432/myapp`（`localhost` でアクセスできる。ポートが公開されているため）。

### 8.3 チームでの活用

Dockerの設定ファイル（`Dockerfile`、`compose.yaml`）をGitリポジトリに含めておけば、新しいメンバーが参加した時に以下だけで環境構築が完了する。

```bash
git clone https://github.com/team/project.git
cd project
docker compose up -d
# → 全部動く
```

「セットアップ手順書を読んで、Node.jsを入れて、PostgreSQLを入れて……」が不要になる。

---

## 9. よくあるトラブルと対処法

### 9.1 ポートが既に使われている

```
Error: Bind for 0.0.0.0:3000 failed: port is already allocated
```

ホスト側のポート3000が既に別のプロセスで使われている。対処法：

```bash
# 別のポートを指定する
docker run -d -p 3001:3000 my-app

# または、使っているプロセスを探して停止する
lsof -i :3000
```

### 9.2 コンテナが起動してすぐ停止する

```bash
# ログを見て原因を確認
docker logs コンテナ名

# よくある原因：
# - CMD のコマンドが間違っている
# - 環境変数が設定されていない
# - ポートが衝突している
```

### 9.3 ファイルの変更が反映されない

ボリュームマウントを使っていない場合、コードを変更してもコンテナには反映されない。

```bash
# イメージを再ビルドして起動
docker compose up --build
```

開発中は `volumes` でホストのコードをマウントすると、再ビルドなしで変更が反映される。

### 9.4 ディスク容量が不足する

Dockerは使わなくなったイメージやコンテナが溜まりやすい。

```bash
# 使っていないリソースを一括削除
docker system prune

# 使っていないボリュームも含めて削除（データが消えるので注意）
docker system prune --volumes
```

---

## 10. 演習問題

### 演習1：Expressアプリをコンテナ化する

Phase 5で作ったExpressアプリ（またはシンプルな新規アプリ）をDocker化しよう。

**要件：**
- `Dockerfile` を作成する
- `.dockerignore` を作成する
- `docker build` でイメージをビルドする
- `docker run` でコンテナを起動する
- ブラウザから `http://localhost:3000` でアクセスできることを確認する

---

### 演習2：Docker ComposeでDB付き環境を構築する

Express + PostgreSQLの環境をDocker Composeで構築しよう。

**要件：**
- `compose.yaml` を作成する
- Expressアプリ（app）とPostgreSQL（db）の2つのサービスを定義する
- `docker compose up` で全サービスが起動する
- アプリからDBに接続できることを確認する

**ヒント：**
- PrismaのDATABASE_URLを `postgresql://postgres:password@db:5432/myapp` に設定する
- `depends_on` で db → app の起動順を制御する

---

### 演習3：チームメンバーの環境構築を体験する

演習2で作った環境を「別のフォルダ」にクローンして、Docker Composeだけで起動できることを確認しよう。

**手順：**
1. 作業ディレクトリを別の場所にコピー（または `git clone`）
2. `.env` ファイルを作成（必要な場合）
3. `docker compose up` で起動
4. ブラウザからアクセスできることを確認

この体験で「Dockerがあれば環境構築が一瞬で終わる」を実感できる。

---

## 11. 理解度チェックリスト

### 基本概念

- [ ] 「イメージ」と「コンテナ」の違いを説明できる
- [ ] Dockerfileの役割を説明できる
- [ ] Dockerを使う理由（環境の統一、軽量性）を説明できる

### 基本操作

- [ ] `docker run` でコンテナを起動できる
- [ ] `docker ps` で起動中のコンテナを確認できる
- [ ] `docker stop` / `docker rm` でコンテナを停止・削除できる
- [ ] `-p` オプションでポートの公開を設定できる

### Dockerfile

- [ ] 基本的なDockerfileを書ける（FROM、WORKDIR、COPY、RUN、CMD）
- [ ] `docker build` でイメージをビルドできる
- [ ] `.dockerignore` の役割を理解している

### Docker Compose

- [ ] `compose.yaml` で複数サービスを定義できる
- [ ] `docker compose up / down` でサービスの起動・停止ができる
- [ ] サービス間の通信にサービス名を使うことを理解している
- [ ] ボリュームでデータを永続化できる

---

## 次のステップ

チェックリストが全部埋まったら、Dockerの基本は完了。

実務では以下のような発展的な内容に触れることになるが、最初から全部覚える必要はない。必要になった時に学べば十分。

| トピック | 概要 |
|---------|------|
| マルチステージビルド | イメージサイズを小さくするためのDockerfileの書き方 |
| Docker Hub | イメージを公開・共有するためのレジストリサービス |
| CI/CD連携 | GitHub Actionsなどで自動テスト・デプロイにDockerを使う |
| Kubernetes（K8s） | 大規模なコンテナ運用を自動管理するツール |
| セキュリティ | rootユーザーを使わない、イメージの脆弱性スキャンなど |
