# 部署流水线配置清单

`.github/workflows/deploy.yml` 把当前仓库代码构建成镜像、通过 SSH 部署到自建服务器，并自动把域名解析到该服务器。
本文档列出流水线需要的全部配置项（示例均为占位值，请替换为真实值）。所有凭证只保存在 GitHub Secrets / Variables，不进入仓库。

流水线文件：

| 文件 | 作用 |
| --- | --- |
| `.github/workflows/deploy.yml` | 流水线：`prepare`（校验 + 预检）→ `deploy`（构建 + 部署）→ `dns`（解析 + 验证） |
| `.github/deploy/docker-compose.deploy.yml` | 服务器上的完整栈：new-api + PostgreSQL 15 + Redis |

## 前置条件

- **服务器**：Linux（x86_64 或 arm64），已安装 Docker Engine 与 Docker Compose v2；SSH 用户可执行 `docker`，并对 `DEPLOY_PATH` 有写权限；主机端口（默认 `3000`）未被占用，且已在云安全组 / 防火墙放行。
- **域名**：NS 已指向 Cloudflare，Zone 处于 Active 状态；API Token 权限为 `Zone → DNS → Edit`，资源范围限定到该 Zone。
- **GitHub 仓库**：按下表配置好 Secrets 与 Variables。

> 私有仓库 + arm64 服务器时，流水线会使用 `ubuntu-24.04-arm` runner，请确认该 runner 对仓库可用并接受其计费。

## Secrets（必填）

| 名称 | 用途 | 示例（占位） |
| --- | --- | --- |
| `DEPLOY_SSH_HOST` | 目标服务器地址；同时作为 A/AAAA 记录目标 | `203.0.113.10` |
| `DEPLOY_SSH_USER` | SSH 用户 | `root` |
| `DEPLOY_SSH_KEY` | SSH 私钥全文（OpenSSH / PEM，**无口令**） | `-----BEGIN OPENSSH PRIVATE KEY-----`<br>`…`<br>`-----END OPENSSH PRIVATE KEY-----` |
| `DEPLOY_DOMAIN` | 目标域名（FQDN，不含协议、端口和路径） | `api.example.com` |
| `CF_API_TOKEN` | Cloudflare API Token（Zone:DNS:Edit） | `cf_token_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` |
| `DEPLOY_DB_PASSWORD` | PostgreSQL 密码，**只能包含十六进制字符** | `openssl rand -hex 24` 的输出 |
| `DEPLOY_REDIS_PASSWORD` | Redis 密码，**只能包含十六进制字符** | `openssl rand -hex 24` 的输出 |
| `DEPLOY_SESSION_SECRET` | 会话密钥，持久化，重启不失效 | `openssl rand -hex 32` 的输出 |

## Secrets（可选）

| 名称 | 用途 | 示例（占位） |
| --- | --- | --- |
| `DEPLOY_SERVER_IP` | DNS 记录目标 IP；仅当 `DEPLOY_SSH_HOST` 不是 IP 字面量（例如经跳板机登录）时必填 | `203.0.113.10` |
| `DEPLOY_SSH_KNOWN_HOSTS` | 固定服务器主机公钥；不填则首次用 `ssh-keyscan` 信任 | `ssh-keyscan -p 22 203.0.113.10` 的输出 |

## Variables

| 名称 | 必填 | 默认值 | 用途 | 示例（占位） |
| --- | --- | --- | --- | --- |
| `CF_ZONE_ID` | 是 | — | Cloudflare Zone ID | `023e105f4ecef8ad9ca31a8372d0c353` |
| `DEPLOY_SSH_PORT` | 否 | `22` | SSH 端口 | `22` |
| `DEPLOY_PATH` | 否 | `/opt/new-api` | 服务器部署目录（建议使用新目录） | `/opt/new-api` |
| `DEPLOY_HOST_PORT` | 否 | `3000` | 容器映射到主机的端口 | `3000` |

## 操作步骤

1. 按上表在 GitHub 仓库 **Settings → Secrets and variables → Actions** 配置 Secrets 与 Variables。
2. 打开 **Actions → Deploy to server → Run workflow**，可选择要部署的分支 / 标签 / SHA（留空使用当前 ref），点击运行。
3. 流水线依次执行：
   - `prepare`：校验配置、通过 SSH 预检服务器（架构、Docker、Compose、目录权限、磁盘空间）；
   - `deploy`：构建镜像并流式传输到服务器，`docker compose -p new-api-deploy up -d`，等待 `new-api` 变为 `healthy`；
   - `dns`：把 `DEPLOY_DOMAIN` 的 A/AAAA 记录指向服务器 IP（存在则更新，不存在则创建，TTL 60，DNS only），再用公共解析器验证。
4. 后续更新代码后重复第 2 步即可；镜像 tag 为 `deploy-<sha7>`，每次部署都会替换容器并清理旧的 `deploy-*` 镜像。

## 验证方法

```bash
# 域名解析
dig +short @1.1.1.1 api.example.com

# 服务状态（服务器上）
docker compose -p new-api-deploy -f /opt/new-api/docker-compose.deploy.yml --env-file /opt/new-api/.env ps
curl http://127.0.0.1:3000/api/status    # 期望包含 "success": true
```

首次访问 `http://<域名>:3000` 需要在 `/api/setup` 完成管理员初始化。

## 常见失败与处理

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `prepare` 报「缺少必填配置」 | Secret / Variable 未配置 | 按错误信息列出的名称补齐 |
| `prepare` 报 SSH 错误 | 密钥错误、端口不通、主机公钥不匹配 | 核对 `DEPLOY_SSH_KEY` / `DEPLOY_SSH_PORT` / `DEPLOY_SSH_KNOWN_HOSTS` |
| `prepare` 报 Docker / Compose / 目录不可写 / 空间不足 | 服务器前置条件不满足 | 安装 Docker 与 Compose v2，改用有权限的用户或更换 `DEPLOY_PATH`，清理磁盘 |
| `deploy` 健康检查失败并已回滚 | 新镜像无法启动 | 查看 job 日志中容器尾部输出；注意回滚只恢复镜像，不恢复数据库结构 |
| 域名解析成功但访问不到 | 主机端口未放行 | 在云安全组 / 防火墙放行 `DEPLOY_HOST_PORT` |
| `dns` 报 Cloudflare 错误 | Token 权限不足、Zone ID 错误、同名记录类型冲突（如已有 CNAME） | 修正 Token / Zone ID 或清理冲突记录后重跑流水线（部署本身幂等） |
| `dns` 写入成功但验证超时 | 公共解析器缓存 / NS 未生效 | 确认域名 NS 已指向 Cloudflare 且 Zone 为 Active，稍后重跑 |

## 凭证轮换注意事项

- **`DEPLOY_DB_PASSWORD`**：数据卷 `pg_data` 在首次部署时用该密码初始化，之后**不要修改**；确需修改时先在服务器侧修改数据库密码，再更新 Secret。
- **`DEPLOY_REDIS_PASSWORD`**：与 `DEPLOY_DB_PASSWORD` 同理，改动后需同步服务器上的 Redis 配置。
- **`DEPLOY_SESSION_SECRET`**：可以直接修改，改动后所有已有会话失效、需要重新登录。
- **`DEPLOY_SSH_KEY`**：更换后请同步更新服务器 `~/.ssh/authorized_keys`。
- 升级前建议在服务器侧备份 `pg_data` 数据卷。

## 接入 HTTPS / 反向代理

当前流水线把容器发布到主机端口，通过 `http://<域名>:<端口>` 访问，应用自身不提供 TLS。若要在 80/443 提供 HTTPS：

1. 在服务器上额外部署反向代理（Nginx / Caddy 等），把 80/443 转发到 `DEPLOY_HOST_PORT`。
2. 在 `.github/deploy/docker-compose.deploy.yml` 的 `new-api.environment` 中**成对**添加：
   - `SESSION_COOKIE_SECURE=true`
   - `SESSION_COOKIE_TRUSTED_URL=https://<域名>`
   两者必须同时设置，只设置其一会导致应用启动失败。
3. 如使用 CDN 或反向代理，请按需设置 `TRUSTED_PROXIES`。

## 更换 DNS 服务商

DNS 逻辑只集中在 `deploy.yml` 的 `dns` job 的两个 step（「Update DNS record」「Verify resolution」）。更换服务商时只替换这两个 step；`prepare` / `deploy` 与配置清单中的服务器部分不需要改动。
