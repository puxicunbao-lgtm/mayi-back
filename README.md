# Argo Node Runner

基于 Node.js 的轻量代理节点运行脚本：从**官方 GitHub Release** 下载 Xray 和 cloudflared（校验 SHA256），通过 Cloudflare Argo 隧道提供 VLESS / VMess / Trojan（WebSocket + TLS）节点，并自带订阅 HTTP 服务。

> **免责声明**：本项目仅供学习和网络技术研究。请遵守所在地法律法规以及部署平台（Railway、Cloudflare 等）的服务条款。部分平台限制代理/VPN 类用途，可能导致账号被停用，请勿使用存放重要项目的账号部署。

## 特性

- 二进制来自官方仓库：`XTLS/Xray-core`、`cloudflare/cloudflared`、`nezhahq/agent`（可选）
- 下载后先校验 SHA256，通过才写入磁盘；可设 `STRICT_VERIFY=true` 强制校验
- 支持固定隧道（token / JSON）和临时隧道（quick tunnel）
- 可选 VLESS + Reality 节点（Railway 需开启 TCP Proxy），密钥可固定在环境变量里
- UUID、Reality 密钥持久化到 `state.json`（需挂载 Volume，或手动固定 UUID）
- 订阅路径可自定义；未设置时由 UUID 派生随机路径
- 哪吒探针默认禁止远程命令执行、校验 TLS
- 日志不输出私钥和订阅内容

## 项目结构

```
.
├── index.js          # 主程序
├── package.json
├── Dockerfile        # 可选，Docker 部署用
├── index.html        # 可选，根路径展示的伪装页
└── README.md
```

## package.json

```json
{
  "name": "node",
  "version": "1.0.0",
  "private": true,
  "main": "index.js",
  "scripts": { "start": "node index.js" },
  "dependencies": {
    "adm-zip": "^0.5.16",
    "axios": "^1.7.0"
  },
  "engines": { "node": "20.x" }
}
```

> `engines.node` 必须 ≥ 18（推荐 20.x）。写成 `">=14"` 会被平台解析为 Node 14，导致 `Cannot find module 'stream/promises'`。

## 部署到 Railway

### 1. 准备 Cloudflare 固定隧道

1. 打开 Cloudflare Zero Trust → Networks → Tunnels → 创建隧道（Cloudflared 类型）。
2. 复制 **token**（一长串 `eyJ...`）。
3. 在隧道的 **Public Hostname** 添加：

   | 项目 | 值 |
   |---|---|
   | Hostname | 你的域名，如 `node.example.com` |
   | Type | **HTTP**（不能选 HTTPS） |
   | URL | `localhost:8001`（与 `ARGO_PORT` 一致） |

### 2. 部署

1. Fork 或上传本仓库到你的 GitHub。
2. Railway → New Project → Deploy from GitHub repo，选择该仓库。
3. 在 **Variables** 添加环境变量（见下表，值不要加引号）。
4. 在 Settings → Networking 生成公网域名。
5. 等待部署完成，查看 Deploy Logs。

### 3. 最小变量示例

```
UUID=你的固定UUID
SUB_PATH=自定义订阅路径
ARGO_DOMAIN=node.example.com
ARGO_AUTH=你的隧道token
```

### 4. 获取订阅

浏览器或客户端访问：

```
https://你的Railway域名/你的SUB_PATH
```

返回的是 base64 订阅内容，直接导入 v2rayN、Clash 系客户端等即可。

### 5. 正常的启动日志

```
使用 token 连接隧道 ...
http server is running on 8080!
xray SHA256 校验通过
xray 已安装
cloudflared SHA256 校验通过
cloudflared 已安装
ArgoDomain: node.example.com
/app/.npm/sub.txt saved
```

## 环境变量

### 基础

| 变量 | 默认 | 说明 |
|---|---|---|
| `UUID` | 自动生成 | 建议手动固定，否则无 Volume 时每次部署都会变 |
| `SUB_PATH` | UUID 派生 | 订阅路径，**不要带 `/`**，不要用 `sub` 这类好猜的值 |
| `PORT` / `SERVER_PORT` | 3000 | HTTP 服务端口，Railway 自动注入，无需设置 |
| `FILE_PATH` | `.npm` | 运行目录 |
| `NAME` | 空 | 节点名称前缀 |
| `SHOW_LOG` | `true` | 是否输出日志 |
| `CHILD_LOG` | `false` | 输出 xray / cloudflared 日志，排错时开启 |
| `KEEP_FILES` | `false` | `true` 则不在 90 秒后删除二进制和配置，便于崩溃后自愈 |

### Argo 隧道

| 变量 | 默认 | 说明 |
|---|---|---|
| `ARGO_DOMAIN` | 空 | 固定隧道域名（不带 `https://`） |
| `ARGO_AUTH` | 空 | 固定隧道 token 或 JSON。**与 `ARGO_DOMAIN` 缺一则退回临时隧道** |
| `ARGO_PORT` | 8001 | xray 内部监听端口，需与 Cloudflare 后台一致 |
| `CFIP` | `104.17.142.146` | 节点使用的优选 IP 或域名 |
| `CFPORT` | 443 | 优选端口 |

### 二进制版本与校验

| 变量 | 默认 | 说明 |
|---|---|---|
| `XRAY_VERSION` | `latest` | 固定版本，如 `v25.10.15`（tag 以 Release 页面为准） |
| `CLOUDFLARED_VERSION` | `latest` | 固定版本，如 `2025.9.1`（tag 不带 `v`） |
| `NEZHA_VERSION` | 空 | 空时 v1 用 latest，v0 用 `v0.20.5`（请先核实该版本存在） |
| `SHA256_WEB` / `SHA256_BOT` / `SHA256_NEZHA` | 空 | 手动指定校验值，优先于自动获取 |
| `STRICT_VERIFY` | `false` | `true`：拿不到校验值就拒绝运行 |

### Reality（可选）

| 变量 | 默认 | 说明 |
|---|---|---|
| `REALITY_PORT` | 空 | 容器内监听端口，如 `4433`；留空则不启用 Reality |
| `REALITY_HOST` | 空 | Railway TCP Proxy 分配的域名，如 `xxx.proxy.rlwy.net` |
| `REALITY_PUBLIC_PORT` | 空 | Railway TCP Proxy 分配的端口，如 `12345` |
| `REALITY_PRIVATE_KEY` | 自动生成 | 固定私钥，避免重新部署后节点失效 |
| `REALITY_PUBLIC_KEY` | 自动生成 | 与私钥配对的公钥，需同时设置 |
| `REALITY_SHORT_ID` | 自动生成 | 16 位十六进制 |
| `REALITY_DEST` | `www.iij.ad.jp` | 伪装的目标站点，需支持 TLS 1.3 |

### 哪吒探针（可选）

| 变量 | 说明 |
|---|---|
| `NEZHA_SERVER` | v1：`nz.example.com:8008`；v0：`nz.example.com` |
| `NEZHA_PORT` | v1 留空；v0 填端口 |
| `NEZHA_KEY` | 密钥 |
| `NEZHA_ALLOW_EXEC` | 默认 `false`，禁止面板远程执行命令 |
| `NEZHA_INSECURE_TLS` | 默认 `false`，自签证书面板才需要开启 |

### 上传与推送（可选）

| 变量 | 说明 |
|---|---|
| `UPLOAD_URL` | Merge-sub 项目地址 |
| `PROJECT_URL` | 本项目公网地址，用于上传订阅或保活 |
| `AUTO_ACCESS` | `true` 开启自动保活（需 `PROJECT_URL`），会向第三方服务提交你的地址 |
| `BOT_TOKEN` / `CHAT_ID` | Telegram 推送，两者都填才生效 |

## 版本固定

默认 `latest`，重新部署可能拉到新版本。建议确认节点可用后固定：

1. 打开 [Xray-core Releases](https://github.com/XTLS/Xray-core/releases/latest) 与 [cloudflared Releases](https://github.com/cloudflare/cloudflared/releases/latest)，记下 tag。
2. 写入变量：

   ```
   XRAY_VERSION=v你看到的版本
   CLOUDFLARED_VERSION=你看到的版本
   ```

3. 每隔一两个月检查更新。cloudflared 太旧的版本可能被 Cloudflare 拒绝连接。

## 可选：Reality（Railway 需 TCP Proxy）

Argo 隧道只转发 HTTP/WebSocket，Reality 需要原始 TCP 端口，所以在 Railway 上要借助 TCP Proxy。不设置 `REALITY_PORT` 则完全不启用，行为与不加这一功能时一致。

### 1. 本地生成密钥（只需一次）

在装有 Node.js 的电脑上运行：

```bash
node -e "const c=require('crypto');const k=c.generateKeyPairSync('x25519');console.log('REALITY_PRIVATE_KEY='+k.privateKey.export({type:'pkcs8',format:'der'}).subarray(-32).toString('base64url'));console.log('REALITY_PUBLIC_KEY='+k.publicKey.export({type:'spki',format:'der'}).subarray(-32).toString('base64url'));console.log('REALITY_SHORT_ID='+c.randomBytes(8).toString('hex'))"
```

### 2. 添加 Railway 变量

```
REALITY_PORT=4433
REALITY_PRIVATE_KEY=上一步输出
REALITY_PUBLIC_KEY=上一步输出
REALITY_SHORT_ID=上一步输出
```

### 3. 开启 TCP Proxy

Railway → 服务 Settings → Networking → **TCP Proxy**，Application Port 填 `4433`（与 `REALITY_PORT` 一致）。保存后得到形如 `xxx.proxy.rlwy.net:12345` 的地址。

### 4. 填入分配的公网地址

```
REALITY_HOST=xxx.proxy.rlwy.net
REALITY_PUBLIC_PORT=12345
```

### 5. 重新部署

订阅里会多出一条名称以 `-reality` 结尾的节点。

### 注意事项

- 私钥只放在 Railway Variables 里，不要提交到仓库。
- TCP Proxy 的地址由平台分配，服务重建后可能变化，变了要同步更新 `REALITY_HOST` 和 `REALITY_PUBLIC_PORT`。
- Reality 直连 Railway 机房 IP，不经过 Cloudflare，速度和风险特征与 Argo 节点不同，可两种都保留对比。
- 开放 TCP 端口转发代理流量，比 HTTP 隧道更容易被平台判定违规，请留意服务条款。
- 不设置密钥变量时，密钥保存在 `state.json`，没有挂载 Volume 则每次部署都会变。

> **Hysteria2 / TUIC 无法在 Railway 使用**：二者基于 UDP/QUIC，Railway 不支持对外暴露 UDP。如需使用，请换用支持 UDP 的 VPS，并使用 sing-box 部署。

## Docker 部署

```dockerfile
FROM node:20-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends openssl ca-certificates tini \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev && npm cache clean --force
COPY index.js ./

RUN mkdir -p /app/.npm && chown -R node:node /app
USER node

ENV FILE_PATH=/app/.npm PORT=3000 KEEP_FILES=true
EXPOSE 3000
VOLUME ["/app/.npm"]

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "index.js"]
```

```bash
docker build -t argo-node .
docker run -d --name argo-node --restart unless-stopped \
  --env-file .env -p 3000:3000 \
  -v argo-data:/app/.npm argo-node
```

`.env` 示例：

```env
UUID=
SUB_PATH=
ARGO_DOMAIN=
ARGO_AUTH=
```

> `env-file` 不会去掉引号，值不要加引号。在 Railway 使用 Dockerfile 且挂载 Volume 时，若遇到写入权限错误，添加变量 `RAILWAY_RUN_UID=0`。

## 常见问题

**访问 `/sub` 返回 404**
订阅路径不是 `sub`。设置 `SUB_PATH`，或在日志里搜索 `SUB_PATH` 查看自动生成的路径。变量值不带 `/`。

**返回 503 `Subscription not ready`**
路径正确，节点尚未生成。查看日志是否有下载失败、校验失败或"无法获取 Argo 域名"。

**`Cannot find module 'stream/promises'`**
Node 版本过低。将 `engines.node` 设为 `20.x`，或设置变量 `NIXPACKS_NODE_VERSION=20`，并重新构建。

**固定隧道节点不通**
1. Cloudflare Public Hostname 类型必须是 **HTTP**，URL 为 `localhost:8001`。
2. `ARGO_DOMAIN` 和 `ARGO_AUTH` 必须同时设置。
3. 客户端的 SNI 和 Host 都应为固定域名。
4. 设置 `CHILD_LOG=true`，日志中应出现 `Registered tunnel connection`。
5. 访问 `https://固定域名/`：返回 502 / 1033 说明隧道未连上，404 说明 URL 或端口不对。

**Reality 节点连不上**
1. 确认 TCP Proxy 的 Application Port 与 `REALITY_PORT` 一致。
2. 确认 `REALITY_HOST`、`REALITY_PUBLIC_PORT` 填的是 TCP Proxy 分配的值，而不是 `REALITY_PORT`。
3. 订阅里的公钥必须与 `REALITY_PRIVATE_KEY` 配对；密钥没固定时，重新部署后需要更新订阅。
4. 设置 `CHILD_LOG=true`，查看 xray 日志中的第一条报错。

**SHA256 校验警告**
日志出现"未做 SHA256 校验"表示该版本的校验值没取到，请用 `SHA256_WEB` / `SHA256_BOT` 手动填写。

**重新部署后节点失效**
未固定 `UUID`，或没有挂载 Volume 导致 `state.json` 丢失。固定 `UUID`；Reality 则固定 `REALITY_PRIVATE_KEY` / `REALITY_PUBLIC_KEY` / `REALITY_SHORT_ID`，或挂载 Volume。

## 安全建议

- 订阅路径和 UUID 等同于节点使用权，不要提交到公开仓库，只放在平台环境变量里。
- 固定二进制版本，核对 SHA256，并设置 `STRICT_VERIFY=true`。
- 不使用的功能（哪吒、上传、Telegram、自动保活）保持留空。
- 平台账号不要存放其他重要项目和密钥。

## 许可

仅供学习交流，使用风险自负。
