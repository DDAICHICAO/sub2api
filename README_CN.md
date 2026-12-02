<div align="center">

<img src="assets/logo.svg" alt="Sub2API Logo" width="128" />

# Sub2API (DDAICHICAO Fork)

[![Go](https://img.shields.io/badge/Go-1.27.4-00ADD8.svg)](https://golang.org/)
[![Vue](https://img.shields.io/badge/Vue-3.4+-4FC08D.svg)](https://vuejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791.svg)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7+-DC382D.svg)](https://redis.io/)
[![Docker](https://img.shields.io/badge/GHCR-ddaichicao%2Fsub2api-2496ED.svg)](https://github.com/DDAICHICAO/sub2api/pkgs/container/sub2api)

**AI API 网关平台 — 订阅配额分发管理与自托管发行版**

[English](README.md) | 中文 | [日本語](README_JA.md)

</div>

---

## 项目简介

本仓库是开源项目 [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) 的自维护 Fork 发行版，持续同步上游主线更新，并针对自托管运维、OpenAI / Codex 协议兼容性与安全依赖做了额外增强。

Sub2API 用于统一管理和分发各类 AI 产品的订阅配额与 API Key（支持 OpenAI / Codex、Claude、Gemini、Antigravity、Grok、TypeSafe 等上游），提供统一鉴权、Token 级精确计费、粘性会话调度、并发/速率控制及可视化运维后台。

### 本 Fork 增强特性

- **独立发行通道与容器镜像**：通过 GitHub Releases 与 `ghcr.io/ddaichicao/sub2api` 发布版本化镜像（`latest` 与固定版本号如 `0.2.29`）。
- **Docker 管理后台一键在线升级**：内置宿主机侧独立更新服务（[`deploy/docker-updater`](deploy/docker-updater/README.md)），无需向应用容器挂载 `docker.sock`，自动完成镜像校验、PostgreSQL `pg_dump` 备份、单容器原地切换与失败回退。
- **OpenAI / Codex 协议与稳定性增强**：
  - 保持官方 Codex 客户端协议与会话关联兼容，及时跟进 Codex 回退版本；
  - 补齐 Responses Lite 与 OAuth 历史消息中的 `web_search` 声明；
  - 完善 Fast / Ultra Fast 请求档位说明与中性出站标识。
- **安全与依赖持续跟进**：升级至 Go 1.27.4 及修复后的前端安全依赖（`vue-i18n`、`follow-redirects` 等）。

## ⚠️ 重要提醒

使用本项目前，请仔细阅读以下内容：

- **服务条款风险**：使用本项目可能违反 Anthropic、OpenAI 等上游服务商的服务条款，请自行评估并承担全部使用风险。
- **合规使用**：请在符合您所在国家或地区法律法规的前提下使用，严禁用于任何违法违规用途。
- **免责声明**：本项目仅供技术学习、研究与个人/内部自托管使用，作者不对因使用本项目导致的账号封禁、服务中断、数据丢失或其他损失承担责任。

---

## 核心功能

- **多平台多账号管理**：支持 OAuth、Setup Token、API Key 等多种上游凭证与分组隔离。
- **API Key 分发与权限控制**：支持用户级、分组级和密钥级限额、倍率及模型路由。
- **精确计费与内置支付**：Token 级用量追踪与成本核算，内置支付宝、微信支付、易支付、Stripe 支持（详见 [`docs/PAYMENT_CN.md`](docs/PAYMENT_CN.md)）。
- **智能调度与高可用**：支持粘性会话、账号级/用户级并发限制、自动故障切换与 WebSocket v2 通道。
- **运维监控与数据管理**：内置错误日志诊断、QPS/延迟看板与可选宿主机数据管理守护进程（[`deploy/DATAMANAGEMENTD_CN.md`](deploy/DATAMANAGEMENTD_CN.md)）。
- **简易模式**：支持通过 `RUN_MODE=simple` 隐藏 SaaS 计费模块，轻量供个人或小团队使用。

## 技术栈

| 组件 | 技术 |
| :--- | :--- |
| 后端 | Go 1.27.4, Gin, Ent, Wire |
| 前端 | Vue 3.4+, Vite 5+, TailwindCSS |
| 数据库 | PostgreSQL 15+（Docker 默认 `postgres:18-alpine`） |
| 缓存 / 队列 | Redis 7+（Docker 默认 `redis:8-alpine`） |

---

## 部署方式

### 方式一：Docker Compose 一键部署（推荐）

包含 Sub2API、PostgreSQL 和 Redis，自动初始化，无需手动执行安装向导。

#### 前置条件

- Docker 20.10+
- Docker Compose v2+

#### 1. 一键脚本准备环境

```bash
mkdir -p sub2api-deploy && cd sub2api-deploy

# 下载本 Fork 的部署准备脚本（拉取 docker-compose.local.yml 并自动生成随机密钥）
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/docker-deploy.sh | bash

# 启动服务
docker compose up -d

# 查看启动日志（若未手动指定管理员账号，自动生成的初始账号密码会打印在日志中）
docker compose logs -f sub2api
```

#### 2. 手动部署

```bash
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api/deploy

cp .env.example .env
chmod 600 .env
nano .env
```

`.env` 中建议重点配置以下环境变量（密钥可用 `openssl rand -hex 32` 生成）：

```env
# 必填：PostgreSQL 密码
POSTGRES_PASSWORD=your_secure_password_here

# 强烈建议固定：防止容器重启后登录态与 2FA 失效
JWT_SECRET=your_jwt_secret_here
TOTP_ENCRYPTION_KEY=your_totp_key_here

# 可选：首次启动自动创建的管理员账号（留空则随机生成并输出到日志）
ADMIN_EMAIL=
ADMIN_PASSWORD=

# 可选：服务暴露端口（默认 8080）
SERVER_PORT=8080
```

启动服务：

```bash
# 推荐：本地目录挂载版（数据保存在 ./data、./postgres_data、./redis_data，方便备份迁移）
mkdir -p data postgres_data redis_data
docker compose -f docker-compose.local.yml up -d

# 或者：Docker 命名卷版
docker compose up -d
```

浏览器访问 `http://<服务器IP>:8080` 即可进入控制台。若未配置 `ADMIN_EMAIL` / `ADMIN_PASSWORD`，可通过以下命令查看初始凭据：

```bash
docker compose -f docker-compose.local.yml logs sub2api | grep "Generated admin"
```

#### 3. 升级与迁移

**常规手动升级：**

```bash
docker compose -f docker-compose.local.yml pull
docker compose -f docker-compose.local.yml up -d
```

**管理后台一键在线升级（本 Fork 特性）：**

在 Docker 宿主机以 `root` 安装一次独立的宿主机更新服务后，即可直接在 Web 管理后台点击升级（自动校验 `ghcr.io/ddaichicao/sub2api:<version>` 并先执行 `pg_dump` 备份，失败自动回退镜像）：

```bash
python3 deploy/docker-updater/install.py
systemctl status sub2api-updater
```

详细机制与排错说明见 [`deploy/docker-updater/README.md`](deploy/docker-updater/README.md)。

**整目录迁移（本地目录版）：**

```bash
# 源服务器打包
docker compose -f docker-compose.local.yml down
cd .. && tar czf sub2api-backup.tar.gz sub2api-deploy/

# 目标服务器解压并启动
tar xzf sub2api-backup.tar.gz && cd sub2api-deploy/
docker compose -f docker-compose.local.yml up -d
```

---

### 方式二：Linux 一键脚本安装（systemd 二进制）

适用于已自行部署 PostgreSQL 15+ 与 Redis 7+ 的 Linux 服务器（支持 `amd64` / `arm64`）：

```bash
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/install.sh | sudo bash
```

启动服务并通过 Web 向导初始化：

```bash
sudo systemctl enable --now sub2api
sudo systemctl status sub2api
# 浏览器访问 http://<服务器IP>:8080 完成数据库、Redis 与管理员初始化
```

卸载：

```bash
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/install.sh | sudo bash -s -- uninstall -y
```

---

### 方式三：Apple Container（macOS）

Apple 芯片 Mac 在 macOS 26 上可通过 Apple `container` 1.1.0+ 本地运行整套服务：

```bash
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api/deploy
./apple-container.sh init
./apple-container.sh up
./apple-container.sh status
```

详见 [`deploy/APPLE_CONTAINER.md`](deploy/APPLE_CONTAINER.md)。

---

### 方式四：源码编译与本地开发搭建

#### 环境要求

- Go 1.27+
- Node.js 20+ 与 pnpm
- PostgreSQL 15+
- Redis 7+

#### 生产单二进制编译（内嵌前端）

```bash
# 1. 克隆本 Fork 仓库
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api

# 2. 构建前端静态资源（输出到 backend/internal/web/dist/）
cd frontend
pnpm install
pnpm run build

# 3. 编译后端（务必带上 -tags embed 才会嵌入前端界面）
cd ../backend
VERSION="$(./scripts/resolve-version.sh)"
go build -tags embed -ldflags="-X main.Version=${VERSION}" -o sub2api ./cmd/server

# 4. 首次运行（不要提前复制 config.yaml，直接启动以触发浏览器 Setup 向导创建管理员）
./sub2api
```

> **提示**：首次启动不要提前创建 `config.yaml`，直接运行 `./sub2api` 后访问 `http://localhost:8080`，通过向导填写数据库、Redis 与管理员信息后会自动生成 `config.yaml`。

#### 本地开发模式（前后端热重载）

```bash
# 终端 1：启动后端
cd backend
go run ./cmd/server

# 终端 2：启动前端开发服务器
cd frontend
pnpm install
pnpm run dev
```

修改 `backend/ent/schema` 后，重新生成 Ent 与 Wire 代码：

```bash
cd backend
go generate ./ent
go generate ./cmd/server
```

---

## 反向代理与运维注意事项

### 1. Nginx 必须开启下划线请求头

使用 Nginx 反代并搭配 Codex CLI 时，必须在 `http` 块中启用：

```nginx
underscores_in_headers on;
```

否则 Nginx 默认会丢弃 `session_id` 等带下划线的请求头，导致多账号粘性会话失效。

### 2. Caddy h2c 转发示例

后端明文端口默认支持 `h2c` 并自动回退 HTTP/1.1（兼容 WebSocket）：

```caddyfile
reverse_proxy 127.0.0.1:8080 {
    transport http {
        versions h2c h1
    }
}
```

### 3. 简易模式（个人 / 小团队）

设置环境变量 `RUN_MODE=simple` 即可隐藏 SaaS 计费相关界面并跳过余额扣费；生产环境需同时设置 `SIMPLE_MODE_CONFIRM=true`。

### 4. 安全与边缘代理配置

- 生产环境建议配合 HTTPS 反向代理，并显式设置 `SECURITY_URL_ALLOWLIST_ALLOW_INSECURE_HTTP=false`。
- 涉及 CDN / 多层代理时的真实客户端 IP 与信任边界配置，见 [`deploy/EDGE_SECURITY.md`](deploy/EDGE_SECURITY.md)。
- 启用管理后台「数据管理」模块需部署宿主机守护进程，见 [`deploy/DATAMANAGEMENTD_CN.md`](deploy/DATAMANAGEMENTD_CN.md)。

---

## 专项功能说明

- **OpenAI Fast / Ultra Fast 策略**：后台 `系统设置 -> 网关服务 -> OpenAI Fast/Flex 策略` 用于控制请求体 `service_tier`（`pass` / `filter` / `block` / `force_priority`），分组级别也可按需配置。
- **OpenAI 原生图片模型**：支持 `gpt-image-1.5` / `2` / `2.5` / `2.6`（`flare` / `sunburst`）通过 `/v1/images/generations` 与 `/v1/images/edits` 调用。
- **Antigravity 账户**：提供 `/antigravity/v1/messages`（Claude）与 `/antigravity/v1beta/`（Gemini）专用端点，支持可选混合调度（建议与 Anthropic 原生账号通过分组隔离）。
- **TypeSafe / Jev**：支持 `POST /v1/systemone`（模型 `jev-latest`）。

---

## 项目结构

```text
sub2api/
├── backend/                  # Go 后端服务（Gin + Ent + Wire）
│   ├── cmd/server/           # 主程序入口
│   ├── ent/                  # Ent Schema 与生成代码
│   └── internal/             # config / handler / service / repository / pkg
├── frontend/                 # Vue 3 + Vite + TailwindCSS 管理后台
├── deploy/                   # 部署与运维资产
│   ├── docker-compose.yml        # Docker Compose（命名卷版）
│   ├── docker-compose.local.yml  # Docker Compose（本地目录挂载版）
│   ├── docker-deploy.sh          # Docker 一键部署准备脚本
│   ├── docker-updater/           # 宿主机 Docker 在线升级服务
│   ├── install.sh                # Linux systemd 一键安装脚本
│   ├── .env.example              # 环境变量模板
│   └── config.example.yaml       # 二进制部署配置模板
└── docs/                     # 功能与支付配置文档
```

---

## 致谢与许可证

- 上游项目：[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)
- 许可证：本项目基于 [GNU 宽通用公共许可证 v3.0](LICENSE)（LGPL-3.0-or-later）开源。
