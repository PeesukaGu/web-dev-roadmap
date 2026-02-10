# Phase 9: Docker + AI活用

> **ゴール：Dockerでアプリの開発・実行環境を構築でき、AIと組み合わせて効率的に運用できる**
> **期間目安：4〜6週間（週数時間ペース）**

---

## 目次

1. [Dockerとは](#1-dockerとは)
2. [Dockerの基本概念](#2-dockerの基本概念)
3. [Dockerのインストール](#3-dockerのインストール)
4. [Dockerfile](#4-dockerfile)
5. [Docker Compose](#5-docker-compose)
6. [開発ワークフローでのDocker活用](#6-開発ワークフローでのdocker活用)
7. [Docker x AI：AIとDockerの組み合わせ](#7-docker-x-aiai-とdockerの組み合わせ)
8. [セキュリティとベストプラクティス](#8-セキュリティとベストプラクティス)
9. [演習問題](#9-演習問題)
10. [理解度チェックリスト](#10-理解度チェックリスト)

---

## 1. Dockerとは

### 1.1 なぜDockerが必要か

Phase 5でバックエンドを学び、Phase 6でチーム開発に入った。ここで必ずぶつかる問題がある。

```
「自分のPCでは動くのに、他の人のPCだと動かない」
「本番サーバーにデプロイしたら動かなくなった」
「新しいメンバーの環境構築に半日かかった」
```

原因は、Node.jsのバージョン、OS、インストール済みのパッケージ、設定ファイルなどが人によって違うから。Dockerはこの「環境の差異」問題を解決する。

### 1.2 Dockerの一言説明

**アプリと、そのアプリが動くのに必要な環境をまるごと「箱」に入れて持ち運べるようにするツール。**

この「箱」を**コンテナ**と呼ぶ。コンテナの中には、OS、ランタイム（Node.jsなど）、ライブラリ、アプリのコード、設定ファイルなど、アプリが動くのに必要なものが全部入っている。

```
従来：「Node.js v20入れて、PostgreSQL入れて、Redis入れて、環境変数設定して...」
Docker：「docker compose up で全部起動」
```

> **雑学ポイント：** Dockerは2013年にSolomon Hykes氏がPyCon（Pythonのカンファレンス）でデモしたのが始まり。わずか5分のデモが世界のインフラを変えた。名前の由来は港湾労働者（docker）。コンテナ船の荷物を積み下ろしする作業員のように、「アプリというコンテナを載せたり降ろしたりする」イメージ。ロゴのクジラも、コンテナを背中に載せている。

### 1.3 コンテナと仮想マシン（VM）の違い

Dockerを理解するには「仮想マシン（VM）」との違いを知っておくと良い。

```
仮想マシン（VM）：
┌─────────────┐  ┌─────────────┐
│   アプリA     │  │   アプリB     │
│   ライブラリ   │  │   ライブラリ   │
│   ゲストOS    │  │   ゲストOS    │  ← OS丸ごと入ってる（重い）
├─────────────┴──┴─────────────┤
│         ハイパーバイザ          │
├──────────────────────────────┤
│           ホストOS             │
└──────────────────────────────┘

Docker（コンテナ）：
┌─────────────┐  ┌─────────────┐
│   アプリA     │  │   アプリB     │
│   ライブラリ   │  │   ライブラリ   │  ← OSなし（軽い）
├─────────────┴──┴─────────────┤
│         Docker Engine         │
├──────────────────────────────┤
│           ホストOS             │
└──────────────────────────────┘
```

| 比較項目 | 仮想マシン（VM） | Docker（コンテナ） |
|----------|-----------------|-------------------|
| 起動時間 | 数分 | 数秒 |
| サイズ | 数GB〜数十GB | 数十MB〜数百MB |
| リソース消費 | 大きい（OS丸ごと動く） | 小さい（OSを共有） |
| 隔離レベル | 完全（OSレベル） | プロセスレベル |
| 用途 | 異なるOSを動かす | アプリの実行環境を揃える |

コンテナはVMと違い、ホストOSのカーネルを共有する。だから軽くて速い。

---

## 2. Dockerの基本概念

### 2.1 イメージとコンテナ

Dockerの最重要概念は**イメージ**と**コンテナ**の2つ。

```
イメージ ＝ 設計図（テンプレート）
コンテナ ＝ 設計図から作った実体（動いているもの）
```

Phase 4のReactで言えば、コンポーネント（関数定義）がイメージ、画面に表示されたインスタンスがコンテナに近い。

```bash
# イメージからコンテナを起動する
docker run nginx

# 「nginx」というイメージを元に、コンテナを1つ作って起動する
# 1つのイメージから何個でもコンテナを作れる
```

### 2.2 レイヤー構造

Dockerイメージは**レイヤー（層）**が重なってできている。

```
┌──────────────────────────┐
│ レイヤー4: アプリのコード    │  ← 自分のコード（よく変わる）
├──────────────────────────┤
│ レイヤー3: npm install     │  ← 依存パッケージ（たまに変わる）
├──────────────────────────┤
│ レイヤー2: Node.js v20     │  ← ランタイム（あまり変わらない）
├──────────────────────────┤
│ レイヤー1: Debian Linux    │  ← ベースOS（ほぼ変わらない）
└──────────────────────────┘
```

変更があったレイヤーとその上だけを再構築する。だから2回目以降のビルドが速い。

### 2.3 レジストリ

イメージを保存・共有する場所を**レジストリ**と呼ぶ。npmにパッケージを公開するのと同じ感覚。

- **Docker Hub**：最大の公式レジストリ。`node`、`postgres`、`nginx` などの公式イメージがある
- **GitHub Container Registry（ghcr.io）**：GitHubが提供するレジストリ

```bash
# Docker Hubからイメージを取得（pull）
docker pull node:20

# 「node」がイメージ名、「20」がタグ（バージョン）
```

### 2.4 よく使うDockerコマンド

```bash
# イメージの操作
docker pull nginx              # イメージを取得
docker images                  # ローカルのイメージ一覧
docker rmi nginx               # イメージを削除

# コンテナの操作
docker run -d -p 3000:3000 --name my-app node-app   # バックグラウンドで起動
docker ps                      # 動いてるコンテナ一覧
docker ps -a                   # 全コンテナ一覧（停止中含む）
docker stop my-app             # コンテナを停止
docker rm my-app               # コンテナを削除
docker logs my-app             # ログを表示

# コンテナの中に入る
docker exec -it my-app bash    # コンテナ内でbashを起動
```

**`-p 3000:3000` の意味：**

```
-p ホスト側ポート:コンテナ側ポート

ホスト（自分のPC）のポート3000へのアクセスを、
コンテナ内のポート3000に転送する

ブラウザ → localhost:3000 → コンテナの3000番ポート → アプリ
```

---

## 3. Dockerのインストール

### 3.1 Docker Desktopのインストール

| OS | 方法 |
|------|------|
| Windows（WSL2） | Docker Desktop for Windows をインストール。WSL2バックエンドを有効化 |
| Mac | Docker Desktop for Mac をインストール |
| Linux | Docker Engine を直接インストール（Docker Desktop も利用可能） |

```bash
# インストール確認
docker --version
# → Docker version 27.x.x

docker compose version
# → Docker Compose version v2.x.x
```

### 3.2 動作確認

```bash
docker run hello-world
```

「Hello from Docker!」というメッセージが表示されれば成功。このコマンドの裏では以下が起きている。

```
1. ローカルに「hello-world」イメージがあるか確認
2. なければDocker Hubからダウンロード（pull）
3. イメージからコンテナを作成
4. コンテナ内のプログラムを実行（メッセージ表示）
5. プログラム終了 → コンテナ停止
```

---

## 4. Dockerfile

### 4.1 Dockerfileとは

Dockerイメージの「レシピ」。テキストファイルに「ベースイメージは何か」「何をインストールするか」「どのコマンドで起動するか」を書く。

### 4.2 Node.jsアプリのDockerfile

Phase 5で作ったExpressアプリをDocker化する例。

```dockerfile
# ベースイメージ（Node.js v20のDebian版）
FROM node:20-slim

# 作業ディレクトリの設定
WORKDIR /app

# package.jsonとpackage-lock.jsonをコピー
# （先にこれだけコピーすることで、npm installのキャッシュが効く）
COPY package*.json ./

# 依存パッケージのインストール
RUN npm ci

# アプリのソースコードをコピー
COPY . .

# アプリが使うポートを宣言
EXPOSE 3000

# コンテナ起動時に実行するコマンド
CMD ["node", "server.js"]
```

### 4.3 各命令の解説

| 命令 | 意味 | 例 |
|------|------|-----|
| `FROM` | ベースにするイメージ | `FROM node:20-slim` |
| `WORKDIR` | コンテナ内の作業ディレクトリ | `WORKDIR /app` |
| `COPY` | ホストのファイルをコンテナにコピー | `COPY . .` |
| `RUN` | ビルド時に実行するコマンド | `RUN npm ci` |
| `EXPOSE` | コンテナが使うポートの宣言（ドキュメント用） | `EXPOSE 3000` |
| `CMD` | コンテナ起動時に実行するコマンド | `CMD ["node", "server.js"]` |
| `ENV` | 環境変数の設定 | `ENV NODE_ENV=production` |

### 4.4 .dockerignore

`.gitignore` のDocker版。コンテナにコピーしたくないファイルを指定する。

```
node_modules
.git
.env
*.md
.DS_Store
```

`node_modules` は特に重要。ホストの `node_modules` をコピーすると、OSの違いで動かないバイナリが混入することがある。コンテナ内で `npm ci` するのが正しい。

### 4.5 イメージのビルドと実行

```bash
# イメージをビルド（カレントディレクトリのDockerfileを使う）
docker build -t my-express-app .
# -t はタグ（名前）をつけるオプション
# . は「Dockerfileがあるディレクトリ」を指す

# コンテナを起動
docker run -d -p 3000:3000 my-express-app
# -d: バックグラウンドで実行
# -p 3000:3000: ポートフォワーディング

# ブラウザで http://localhost:3000 にアクセスして確認
```

### 4.6 マルチステージビルド

Reactアプリ（Phase 4で作ったもの）は、ビルド後の静的ファイルだけあれば良い。開発用ツールは本番イメージに入れたくない。**マルチステージビルド**で解決する。

```dockerfile
# === ステージ1: ビルド ===
FROM node:20-slim AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
# ここで dist/ フォルダにビルド成果物ができる

# === ステージ2: 本番用 ===
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```
ステージ1（builder）：Node.js環境でnpm run build → 成果物を生成
ステージ2（本番）   ：Nginxだけの軽いイメージに成果物をコピー

結果：数百MBのNode.js環境が不要になり、イメージが数十MBで済む
```

---

## 5. Docker Compose

### 5.1 Docker Composeとは

実際のアプリは複数のサービスで構成されることが多い。

```
フロントエンド（React） + バックエンド（Express） + DB（PostgreSQL）
```

これらを1つずつ `docker run` で起動・管理するのは面倒。Docker Composeを使うと、1つのファイル（`compose.yaml`）に全サービスを定義し、まとめて起動できる。

### 5.2 compose.yamlの例

Phase 5の構成（Express + PostgreSQL）をDocker Compose化する。

```yaml
services:
  # バックエンドAPI
  api:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:password@db:5432/myapp
      NODE_ENV: development
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./backend:/app
      - /app/node_modules

  # データベース
  db:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

### 5.3 compose.yamlの読み方

```yaml
services:        # サービス（コンテナ）の定義
  api:           # サービス名（自由に決められる）
    build: ./backend    # このディレクトリのDockerfileでビルド
    ports:              # ポートフォワーディング
      - "3000:3000"     #   ホスト:コンテナ
    environment:        # 環境変数
      DATABASE_URL: ... #   コンテナ内で使える環境変数
    depends_on:         # 依存関係（dbが起動してからapiを起動）
      db:
        condition: service_healthy
    volumes:            # ボリューム（後述）
      - ./backend:/app  #   ホストのファイルをコンテナ内にマウント

  db:
    image: postgres:16  # Docker Hubの公式イメージをそのまま使う
    volumes:
      - db-data:/var/lib/postgresql/data  # 名前付きボリューム

volumes:
  db-data:              # 名前付きボリュームの宣言（DBデータの永続化）
```

### 5.4 ボリューム

コンテナを削除するとコンテナ内のデータも消える。消えたら困るデータ（DB、ファイルアップロードなど）は**ボリューム**を使って永続化する。

```yaml
volumes:
  # バインドマウント：ホストのフォルダをそのままマウント
  - ./backend:/app          # 開発時に便利（ファイル変更が即反映）

  # 名前付きボリューム：Dockerが管理する永続領域
  - db-data:/var/lib/postgresql/data   # DBデータの永続化
```

### 5.5 Docker Composeの基本操作

```bash
# 全サービスをビルド＆起動
docker compose up -d

# ログの確認
docker compose logs -f          # 全サービスのログ
docker compose logs -f api      # 特定サービスのログ

# サービスの停止
docker compose down

# サービスの停止 + ボリューム削除（DBデータも消える）
docker compose down -v

# 特定サービスだけ再ビルド
docker compose build api

# コンテナ内でコマンド実行
docker compose exec api bash
docker compose exec db psql -U postgres
```

### 5.6 フロントエンド + バックエンド + DBの完全構成

Phase 4〜5で作った構成を全てDocker化する例。

```yaml
services:
  # フロントエンド（React + Vite）
  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      VITE_API_URL: http://localhost:3000

  # バックエンド（Express）
  api:
    build: ./backend
    ports:
      - "3000:3000"
    volumes:
      - ./backend:/app
      - /app/node_modules
    environment:
      DATABASE_URL: postgresql://postgres:password@db:5432/myapp
      NODE_ENV: development
    depends_on:
      db:
        condition: service_healthy

  # データベース（PostgreSQL）
  db:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

```bash
# これだけで全環境が起動する
docker compose up -d

# 新しいメンバーがジョインした時：
git clone <リポジトリURL>
docker compose up -d
# → 環境構築完了。半日が数分になる。
```

---

## 6. 開発ワークフローでのDocker活用

### 6.1 開発用と本番用の使い分け

開発中はコード変更を即座に反映したい。本番では安定・軽量であることが重要。この2つは要件が違う。

```yaml
# compose.yaml（開発用）
services:
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev    # 開発用Dockerfile
    volumes:
      - ./backend:/app              # ソースコードをマウント（変更即反映）
      - /app/node_modules
    command: npm run dev             # nodemonで自動再起動
```

```dockerfile
# Dockerfile.dev（開発用）
FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npm", "run", "dev"]
```

```dockerfile
# Dockerfile（本番用）
FROM node:20-slim AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "server.js"]
```

### 6.2 ホットリロードの設定

開発時にコードを変更したら自動でサーバーが再起動してほしい。バインドマウント + nodemon（またはViteの開発サーバー）で実現できる。

```json
// backend/package.json
{
  "scripts": {
    "dev": "nodemon server.js",
    "start": "node server.js"
  }
}
```

```yaml
# compose.yaml
services:
  api:
    volumes:
      - ./backend:/app           # ← これでホストのファイル変更がコンテナに反映
      - /app/node_modules        # ← node_modulesはコンテナのものを使う
    command: npm run dev         # ← nodemonでファイル変更を監視
```

### 6.3 Dev Containers（VS Code統合）

VS Codeの**Dev Containers**拡張を使うと、Dockerコンテナの中で直接開発ができる。

```
通常の開発：
  ホストPC上のVS Code → ホストPC上のNode.js → アプリ実行

Dev Containers：
  ホストPC上のVS Code → コンテナ内のNode.js → アプリ実行
  （VS Codeの拡張機能もコンテナ内で動く）
```

```json
// .devcontainer/devcontainer.json
{
  "name": "Node.js Dev",
  "dockerComposeFile": "../compose.yaml",
  "service": "api",
  "workspaceFolder": "/app",
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode"
      ]
    }
  }
}
```

これにより「VS Codeで開く→コンテナ内で開発」がシームレスになる。新メンバーの環境構築が「リポジトリをcloneしてVS Codeで開く」だけで完了する。

---

## 7. Docker x AI：AI とDockerの組み合わせ

ここからがこのPhaseの目玉。Dockerと AI を組み合わせると、開発効率が大幅に上がる。

### 7.1 AIでDockerfileを生成する

Dockerfile やcompose.yamlの記法は覚えることが多い。AIに生成させて、内容を確認する方法が効率的。

**プロンプト例：**

```
以下のNode.js（Express）アプリをDocker化したい。

- Node.js v20を使用
- package.jsonでnpm ciする
- 本番用はマルチステージビルドでイメージを小さくしたい
- ポートは3000
- .dockerignoreも作って

プロジェクト構成：
├── server.js
├── routes/
├── package.json
└── package-lock.json
```

**AIに確認すべきポイント：**

| 確認項目 | なぜ確認するか |
|----------|---------------|
| ベースイメージのバージョン | `node:20` と `node:20-slim` と `node:20-alpine` の違いを理解する |
| `npm ci` vs `npm install` | CI環境ではロックファイルに基づく `npm ci` が正しい |
| COPY の順番 | package.json を先にコピーしないとキャッシュが効かない |
| `CMD` の書き方 | exec形式 `["node", "server.js"]` が推奨される理由 |

AIが生成したDockerfileを「そのまま使う」のではなく、「なぜこう書いてあるのか」を理解してから使う。Phase 4で学んだAIコード活用の原則と同じ。

### 7.2 AIでDockerのトラブルを解決する

Docker関連のエラーは初学者にとって難解。AIへの質問が効果的。

**よくあるエラーと質問の仕方：**

```
【エラー】
docker compose up でこのエラーが出た：
Error response from daemon: driver failed programming external connectivity
on endpoint api: Bind for 0.0.0.0:3000 failed: port is already allocated

【やりたいこと】
Express APIをポート3000で起動したい

【試したこと】
docker compose down してから再度 up したが同じエラー
```

AIに聞く時は、Phase 3で学んだ「3点セット」（やりたいこと・エラー・試したこと）を使う。Docker特有の情報として `docker compose logs` の出力も添えると精度が上がる。

### 7.3 AIでcompose.yamlを設計する

新しいプロジェクトの構成をAIと相談しながら決める。

**プロンプト例：**

```
以下の構成でdocker compose環境を作りたい。

フロントエンド：React + Vite（ポート5173）
バックエンド：Express（ポート3000）
DB：PostgreSQL 16
キャッシュ：Redis

要件：
- 開発時はホットリロードが効くようにしたい
- DBのデータは永続化したい
- バックエンドはDBの起動を待ってから起動したい
- 環境変数は.envファイルから読み込みたい

compose.yaml を作成してください。
```

AIが生成した設定を検証する時のチェックリスト：

- [ ] ポートの重複がないか
- [ ] `depends_on` で起動順序が正しいか
- [ ] ボリュームで必要なデータが永続化されているか
- [ ] 環境変数に機密情報がハードコードされていないか
- [ ] `healthcheck` が適切に設定されているか

### 7.4 AIコーディングツール + Docker

Claude CodeなどのAIコーディングツールは、Dockerコンテナの管理にも使える。

**Claude Codeでの活用例：**

```bash
# Claude Codeに直接指示する例

# Dockerfileの作成
"このExpressプロジェクトのDockerfileを作って。本番用とdev用を分けて"

# docker compose環境のデバッグ
"docker compose up したらapiコンテナが起動しない。ログを見て原因を教えて"

# 設定の最適化
"このDockerfileのイメージサイズを小さくする方法を提案して"
```

CLAUDE.mdにDocker関連のルールを追加しておくと、AIがプロジェクトのDocker構成を理解した上で作業してくれる。

```markdown
# CLAUDE.md に追加する例

## Docker構成
- 開発環境は docker compose up で起動
- Dockerfile.dev: 開発用（ホットリロード対応）
- Dockerfile: 本番用（マルチステージビルド）
- DBはPostgreSQL 16、ポート5432
- docker compose exec api bash でコンテナに入れる
```

### 7.5 ローカルでAIモデルを動かす

Dockerを使えば、AIモデル（LLM）をローカル環境で動かすこともできる。APIキーの料金を気にせず実験したい時や、機密データを外部に送りたくない時に有効。

**Ollamaを使った例：**

```yaml
# compose.yaml
services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama-data:/root/.ollama
    # GPUを使う場合（NVIDIA）
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

volumes:
  ollama-data:
```

```bash
# 起動
docker compose up -d

# モデルをダウンロード
docker compose exec ollama ollama pull llama3.2

# チャットしてみる
docker compose exec ollama ollama run llama3.2 "Dockerとは何か、初心者にもわかるように説明してください"
```

Phase 5で学んだAI API連携と組み合わせることもできる。

```javascript
// Ollama はOpenAI互換のAPIを提供する
const response = await fetch("http://localhost:11434/v1/chat/completions", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "llama3.2",
    messages: [{ role: "user", content: "Hello!" }]
  })
});
```

外部のAI APIと同じインターフェースで使える。つまり、Phase 5で書いたAI API連携のコードの接続先を `localhost:11434` に変えるだけで、ローカルAIに切り替えられる。

### 7.6 AIを使った開発環境の自動構築

プロジェクトの `README.md` や技術スタックの情報をAIに渡して、Docker環境を一から構築させることもできる。

**実践的なワークフロー：**

```
1. 既存プロジェクトのpackage.json、ディレクトリ構成をAIに見せる
2. 「この構成に合ったDockerfile と compose.yaml を作って」と依頼
3. AIが生成した設定を確認・修正
4. docker compose up で動作確認
5. 問題があればエラーログをAIに見せて修正
```

このサイクルを回すことで、Docker経験がなくても実用的な環境を構築できる。ただし、Phase 4で学んだ通り「AIが生成したものを理解せずに使う」のはNG。各設定の意味を確認しながら進めること。

---

## 8. セキュリティとベストプラクティス

### 8.1 セキュリティの基本

```dockerfile
# root ユーザーで実行しない
FROM node:20-slim
RUN groupadd -r appuser && useradd -r -g appuser appuser
WORKDIR /app
COPY --chown=appuser:appuser . .
USER appuser
CMD ["node", "server.js"]
```

| ルール | 理由 |
|--------|------|
| rootユーザーで実行しない | コンテナが攻撃された場合の被害範囲を限定する |
| 不要なパッケージを入れない | 攻撃対象を減らす。`slim` や `alpine` ベースを使う |
| `.env` をイメージに含めない | `.dockerignore` に追加する。機密情報はビルド時に入れない |
| 最新のベースイメージを使う | セキュリティパッチが適用されている |

### 8.2 イメージサイズの最適化

```
node:20         → 約1GB（フルイメージ。デバッグツール等が全部入り）
node:20-slim    → 約200MB（不要なパッケージを除去）
node:20-alpine  → 約140MB（Alpine Linux ベース。最小構成）
```

開発時は `slim`、本番でサイズが重要なら `alpine` を検討する。`alpine` は一部のnpmパッケージでビルドに問題が出ることがあるので注意。

### 8.3 よくある間違い

| やりがちなこと | 正しいやり方 |
|--------------|------------|
| `node_modules` をCOPYに含める | `.dockerignore` に追加して、コンテナ内で `npm ci` する |
| 環境変数をDockerfileにハードコード | `compose.yaml` の `environment` か `.env` ファイルで渡す |
| `latest` タグを使う | バージョンを明示する（`node:20-slim`） |
| 全部1つのコンテナに入れる | サービスごとにコンテナを分ける（Express、PostgreSQL、Redisなど） |

---

## 9. 演習問題

### 演習1：ExpressアプリのDocker化

Phase 5で作成したExpressアプリ（TodoAPI）をDocker化しよう。

**要件：**
- Dockerfileを作成し、`docker build` でイメージを構築できる
- `docker run` でコンテナを起動し、APIにアクセスできる
- `.dockerignore` を作成する

### 演習2：Docker Compose環境の構築

Express + PostgreSQL の構成をDocker Composeで管理しよう。

**要件：**
- `compose.yaml` を作成
- `docker compose up` で全サービスが起動する
- PostgreSQLのデータはボリュームで永続化する
- バックエンドはDBの起動を待ってから起動する（`depends_on` + `healthcheck`）

### 演習3：フルスタック構成のDocker化

React（フロント）+ Express（API）+ PostgreSQL（DB）の3層構成をDocker Composeで管理しよう。

**要件：**
- 各サービスのDockerfileを作成
- 開発時はホットリロードが効くようにする（バインドマウント）
- 1コマンド（`docker compose up`）で全環境が起動する
- 新しいメンバーが `git clone` → `docker compose up` だけで開発を始められる

### 演習4：AIを活用したDocker環境構築

AIを使って以下のDocker環境を構築しよう。

**要件：**
- AIにプロジェクト構成を伝えて、Dockerfile と compose.yaml を生成させる
- AIが生成した設定の各行の意味を自分で説明できるようにする
- 動作確認し、問題があればエラーログをAIに見せて修正する
- 最終的に動く環境ができたら、AIに生成させた部分と自分で修正した部分を記録する

**余裕があれば：**
- Ollamaコンテナを追加して、ローカルAIモデルをアプリに組み込む
- Dev Containersの設定を追加して、VS Codeからコンテナ内開発できるようにする

---

## 10. 理解度チェックリスト

### Docker基礎

- [ ] Dockerの役割を「環境の差異を解決するツール」として説明できる
- [ ] イメージとコンテナの違いを説明できる
- [ ] `docker run`、`docker ps`、`docker stop` を使える
- [ ] コンテナとVMの違いをざっくり説明できる

### Dockerfile

- [ ] Node.jsアプリのDockerfileを書ける
- [ ] `FROM`、`WORKDIR`、`COPY`、`RUN`、`CMD` の意味がわかる
- [ ] `.dockerignore` を作成できる
- [ ] マルチステージビルドの目的を説明できる

### Docker Compose

- [ ] `compose.yaml` でマルチサービス構成を定義できる
- [ ] `docker compose up` / `docker compose down` を使える
- [ ] ボリュームを使ったデータの永続化ができる
- [ ] `depends_on` でサービスの起動順序を制御できる

### 開発ワークフロー

- [ ] 開発用と本番用のDocker設定の違いを説明できる
- [ ] バインドマウントでホットリロード環境を作れる
- [ ] `docker compose exec` でコンテナ内のコマンドを実行できる

### Docker x AI

- [ ] AIにDockerfileの生成を依頼し、内容を検証できる
- [ ] Dockerのエラーログを「3点セット」でAIに質問できる
- [ ] CLAUDE.mdにDocker構成の情報を追加できる
- [ ] ローカルでAIモデルをDockerコンテナとして起動できる（概念を理解している）

---

## 次のステップ

チェックリストが全部埋まったら、実際のプロジェクトでDockerを活用していこう。

ここまでで、アプリケーション開発（Phase 1〜5）、チーム開発（Phase 6〜7）、AI活用（Phase 8）、そして環境構築の自動化（Phase 9）と、Web開発の全体像を一通りカバーした。

実務では、さらにCI/CD（GitHub ActionsでのDockerビルド自動化）、クラウドへのデプロイ（AWS、GCP、Vercelなど）、Kubernetes（大規模なコンテナ管理）といった技術が出てくる。Dockerの基礎があれば、これらの技術にもスムーズに入れる。
