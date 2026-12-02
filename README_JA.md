<div align="center">

<img src="assets/logo.svg" alt="Sub2API Logo" width="128" />

# Sub2API (DDAICHICAO Fork)

[![Go](https://img.shields.io/badge/Go-1.27.4-00ADD8.svg)](https://golang.org/)
[![Vue](https://img.shields.io/badge/Vue-3.4+-4FC08D.svg)](https://vuejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791.svg)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7+-DC382D.svg)](https://redis.io/)
[![Docker](https://img.shields.io/badge/GHCR-ddaichicao%2Fsub2api-2496ED.svg)](https://github.com/DDAICHICAO/sub2api/pkgs/container/sub2api)

**サブスクリプション枠の配布・管理向け AI API ゲートウェイ（セルフホスト Fork 版）**

[English](README.md) | [中文](README_CN.md) | 日本語

</div>

---

## 概要

本リポジトリは [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) の独自メンテナンス Fork 版です。アップストリームの更新を継続的に取り込みつつ、セルフホスト運用、OpenAI / Codex プロトコル互換性、セキュリティ更新を強化しています。

Sub2API は複数の AI プロバイダー（OpenAI / Codex、Claude、Gemini、Antigravity、Grok、TypeSafe 等）のサブスクリプション枠や API キーを一元管理・配布し、認証、トークン単位課金、スティッキーセッション、同時実行・レート制限、管理画面を提供します。

### 本 Fork の主な拡張点

- **独自リリース & コンテナイメージ**：GitHub Releases および `ghcr.io/ddaichicao/sub2api`（`latest` および `0.2.29` などの固定タグ）で配信。
- **管理画面からの Docker ワンクリックオンライン更新**：ホスト常駐の独立アップデータ（[`deploy/docker-updater`](deploy/docker-updater/README.md)）により、アプリコンテナへ `docker.sock` をマウントせず、イメージ検証・PostgreSQL `pg_dump` バックアップ・インプレース切替・失敗時ロールバックを自動化。
- **OpenAI / Codex プロトコル強化**：公式 Codex クライアントのセッション整合性維持、フォールバック版数の追従、Responses Lite / OAuth 履歴での `web_search` 宣言補完、Fast / Ultra Fast ティア対応。
- **セキュリティ & 依存関係の追従**：Go 1.27.4 へのアップグレードおよびフロントエンド依存関係（`vue-i18n`、`follow-redirects` 等）の脆弱性修正。

## ⚠️ ご利用上の注意

- **利用規約リスク**：本プロジェクトの利用は Anthropic・OpenAI などの各プロバイダー利用規約に抵触する可能性があります。すべてのリスクは利用者の自己責任となります。
- **法令遵守**：お住まいの国・地域の法令を遵守して利用してください。
- **免責事項**：技術学習・検証および個人・内部セルフホスト目的で提供しています。アカウント停止やデータ損失等について作者は責任を負いません。

---

## デプロイ方法

### 方法 1：Docker Compose（推奨）

Sub2API・PostgreSQL・Redis をまとめて起動し、初回起動時に自動初期化されます。

#### クイックスタート

```bash
mkdir -p sub2api-deploy && cd sub2api-deploy

# デプロイ準備スクリプトを実行（docker-compose.local.yml の取得と秘密鍵の自動生成）
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/docker-deploy.sh | bash

# サービス起動
docker compose up -d

# ログ確認（ADMIN_EMAIL/PASSWORD 未設定時は自動生成された初期アカウントが出力されます）
docker compose logs -f sub2api
```

#### 手動セットアップ

```bash
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api/deploy

cp .env.example .env
chmod 600 .env
nano .env
```

`.env` の主な設定項目（秘密鍵は `openssl rand -hex 32` で生成推奨）：

```env
POSTGRES_PASSWORD=your_secure_password_here
JWT_SECRET=your_jwt_secret_here
TOTP_ENCRYPTION_KEY=your_totp_key_here
ADMIN_EMAIL=
ADMIN_PASSWORD=
SERVER_PORT=8080
```

```bash
# 推奨：ローカルディレクトリマウント版（バックアップ・移行が容易）
mkdir -p data postgres_data redis_data
docker compose -f docker-compose.local.yml up -d

# または：Docker 名前付きボリューム版
docker compose up -d
```

ブラウザで `http://<サーバーIP>:8080` にアクセスしてください。

#### アップグレード

```bash
# 手動アップグレード
docker compose -f docker-compose.local.yml pull
docker compose -f docker-compose.local.yml up -d
```

管理画面からのオンラインアップグレードを有効にする場合は、Docker ホスト上で一度だけ以下を実行します（詳細は [`deploy/docker-updater/README.md`](deploy/docker-updater/README.md)）：

```bash
python3 deploy/docker-updater/install.py
systemctl status sub2api-updater
```

---

### 方法 2：Linux バイナリインストール（systemd）

PostgreSQL 15+ と Redis 7+ が構築済みの Linux サーバー向け（`amd64` / `arm64`）：

```bash
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/install.sh | sudo bash
sudo systemctl enable --now sub2api
```

ブラウザで `http://<サーバーIP>:8080` を開き、セットアップウィザードで初期設定を完了してください。

---

### 方法 3：Apple Container（macOS）

macOS 26 + Apple `container` 1.1.0+ 環境でのローカル実行：

```bash
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api/deploy
./apple-container.sh init
./apple-container.sh up
./apple-container.sh status
```

詳細は [`deploy/APPLE_CONTAINER.md`](deploy/APPLE_CONTAINER.md) を参照してください。

---

### 方法 4：ソースからのビルド & ローカル開発

前提条件：Go 1.27+、Node.js 20+（pnpm）、PostgreSQL 15+、Redis 7+

```bash
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api

# フロントエンドをビルド（backend/internal/web/dist/ に出力）
cd frontend && pnpm install && pnpm run build

# フロントエンド埋め込みでバックエンドをビルド
cd ../backend
VERSION="$(./scripts/resolve-version.sh)"
go build -tags embed -ldflags="-X main.Version=${VERSION}" -o sub2api ./cmd/server

# 初回起動（config.yaml を事前に置かずに起動し、ブラウザのセットアップウィザードで管理者を作成）
./sub2api
```

ローカル開発（ホットリロード）：

```bash
# バックエンド
cd backend && go run ./cmd/server

# フロントエンド
cd frontend && pnpm install && pnpm run dev
```

---

## リバースプロキシ・運用メモ

- **Nginx**：Codex CLI 等の `session_id` ヘッダー欠落を防ぐため、`http` ブロックに `underscores_in_headers on;` を必ず設定してください。
- **Caddy**：`transport http { versions h2c h1 }` で `h2c` と HTTP/1.1（WebSocket）フォールバックを利用できます。
- **シンプルモード**：`RUN_MODE=simple` で課金機能を非表示化できます（本番環境では `SIMPLE_MODE_CONFIRM=true` が必要）。
- **エッジセキュリティ & データ管理**：[`deploy/EDGE_SECURITY.md`](deploy/EDGE_SECURITY.md) および [`deploy/DATAMANAGEMENTD_CN.md`](deploy/DATAMANAGEMENTD_CN.md) を参照してください。

---

## クレジット・ライセンス

- アップストリーム：[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)
- ライセンス：[GNU Lesser General Public License v3.0](LICENSE)（LGPL-3.0-or-later）
