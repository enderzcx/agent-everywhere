# extras / nmem-memory-hub.md

> 给 agent 装一个长记忆 · 跨工具 + 跨设备共享记忆。

## 它解决啥问题

- Claude / Codex / Cursor 每次新会话失忆
- 切工具丢上下文
- 换设备得重新讲

**nmem (Nowledge Mem)** 把记忆放在你**任意常开机器**上，所有工具/设备读同一个脑。

---

## 架构

```
任意常开机器（VPS / Mac mini / 笔记本）
└─ Nowledge Mem Desktop 监听 :14242
   └─ Cloudflare Tunnel (可选) → 公网入口
                                  ↓
   ┌────────┬──────────┬────────┬─────────┬────────┐
  Claude   Codex     Cursor   浏览器扩展  手机 app
  Code     CLI       IDE      (ChatGPT等)
```

数据自托管 · API Key 可一键 rotate · 月费 0 元。

---

## 步骤

### 1. 装 nmem Desktop（主机端 / 记忆中心）

→ https://mem.nowledge.co/zh → 下载对应 OS 的桌面客户端 → 装 → 启动

启动后默认监听 `127.0.0.1:14242`。

### 2. 开启 Access Anywhere

打开 nmem Desktop → 设置 → **随处访问 Mem** → 二选一：

**方式 A · Quick link**（推荐 · 1 分钟）
- 点 **Start** → 等状态变 **Live**
- 拿到一个 `*.trycloudflare.com` 域名 + API Key

**方式 B · 自有域名**
- 需要你自己的 Cloudflare 账号 + 一个域名

### 3. 同 LAN 设备直连

如果你只在家里 LAN 用，**不用 tunnel**。打开 nmem 设置 → **允许同 Wi-Fi 下的设备访问** → 拨开。

LAN 设备直接用 `http://主机LAN_IP:14242` + API Key 接入。

### 4. 装 nmem CLI（每台客户端机器）

```bash
# uvx 一次性运行（无需安装）
uvx --from nmem-cli nmem --version

# 或 pip 装
pip install nmem-cli
```

### 5. 配 client（每台设备）

```bash
nmem config client set url https://your-tunnel.trycloudflare.com
nmem config client set api-key nmem_xxxxxxxxxxxx
```

或环境变量（优先级更高）：

```bash
export NMEM_API_URL="https://your-tunnel.trycloudflare.com"
export NMEM_API_KEY="nmem_xxxxxxxxxxxx"
```

### 6. 验证

```bash
# 健康检查
nmem status

# 搜索（连到主机的记忆库）
nmem m search "X"
```

如果返回 JSON 含 "status": "ok" 和搜索结果 — **通了**。

---

## 接入各 agent

### Claude Code

```bash
claude plugin marketplace add nowledge-co/community
claude plugin install nowledge-mem@nowledge-community
```

插件会自动读 `~/.nowledge-mem/config.json`（你 step 5 设的）。SessionStart hook 自动加载 working memory，PreCompact/Stop hook 自动入库。

### Codex CLI

在 `~/.codex/config.toml` 末尾加：

```toml
[mcp_servers.nowledge-mem]
url = "https://your-tunnel.trycloudflare.com/mcp/"

[mcp_servers.nowledge-mem.http_headers]
APP = "Codex"
Authorization = "Bearer nmem_xxxxxxxxxxxx"
"X-NMEM-API-Key" = "nmem_xxxxxxxxxxxx"
```

Codex 自带 MCP 客户端，下次启动自动接入。

### Cursor

`nmem config mcp show --host cursor` → 把输出粘贴到 Cursor MCP 设置里。

### 浏览器扩展

Chrome / Edge 扩展商店搜 **Nowledge Mem** → 装 → 扩展设置里填同样的 URL + API Key。

捕获你在 ChatGPT / Claude / Gemini 网页对话的关键思考。

---

## 自动入库 · 入门玩法

agent 入库不用手动。Claude Code 插件配好后：
- 每次 session 结束自动捕获对话 → 提炼成 memory
- 你下次开新 session，SessionStart hook 自动把 Working Memory 注入 system prompt

你能做的：
- `nmem m search "<关键词>"` 主动搜
- `nmem m add "..."` -t "标题" -i 0.8 手动加（重要决策可标 importance 高）
- 浏览器开 `<tunnel URL>/app` 看知识图谱可视化

---

## 常见踩坑

| 症状 | 原因 |
|---|---|
| Quick link 一直 Pending | 网络挡 QUIC。设 `export TUNNEL_TRANSPORT_PROTOCOL=http2` 重试 |
| `401 Missing API key` | 代理剥离 Authorization header。改用 `?nmem_api_key=...` 查询参数 |
| `429 Too many invalid auth attempts` | 错误 key 反复重试。等几分钟 或 Rotate key |
| 跨机搜索很慢 | Cloudflare Tunnel 首次握手 ~1.5s，后续 200-500ms。LAN 直连 <50ms |

---

## 进一步

- 文档：https://mem.nowledge.co/zh/docs
- Remote access 详解：https://mem.nowledge.co/zh/docs/remote-access
