# network / tailscale.md

> 入门方案 · 免费 · 5 分钟。

## 它是什么

Tailscale 把你所有设备组成一个**虚拟内网**，每台设备分一个固定 100.x.x.x IP。
即使设备在不同物理网络（家里 / 4G / 公司），用这个 IP 都能直接通。

底层是 WireGuard P2P，加密 + 零信任。

## 步骤

### 1. 注册账号

→ https://login.tailscale.com → Google/GitHub/Email 三选一登

免费档 100 台设备，**够个人用一辈子**。

### 2. 主机端装

#### macOS

```bash
brew install --cask tailscale
open /Applications/Tailscale.app
```

菜单栏 logo → Log in → 浏览器走 OAuth → 回来看到 100.x.x.x 即可。

#### Windows

```powershell
winget install --id Tailscale.Tailscale -e --accept-package-agreements --accept-source-agreements
```

启动 Tailscale 客户端 → Sign In → 浏览器 OAuth。

#### Linux

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

会输出一个 URL，浏览器打开授权。

### 3. 客户端（手机）

App Store / Google Play 搜 **Tailscale** → 装 → 登同账号 → 开关打开。

### 4. 拿到 100.x IP

```bash
# Mac/Linux
tailscale ip -4

# Windows
tailscale ip -4    # 装完 PATH 里就有

# 或在主机端 RustDesk 主界面看监听 IP（启用直接 IP 访问后会显示 100.x）
```

### 5. 连

任意设备的 RustDesk 里输主机的 100.x.x.x IP → 输密码 → 连。

**家里 LAN / 外面 4G / 出差咖啡店 — 同一个 100.x IP 通用**。

---

## 延迟性能

| 场景 | 路径 | 延迟 |
|---|---|---|
| 家 LAN | LAN 直连（Tailscale 检测到自动走 LAN） | <50 ms |
| 外网 P2P 成功 | WireGuard 直连 | 30-80 ms |
| 外网 P2P 失败 | DERP relay（境外节点：东京/新加坡） | 80-150 ms |

国内 NAT 友好度差，P2P 成功率 ~50-70%。失败时走 DERP 中继，从国内访问可能跨境抖。如果觉得不稳，换 **[vps-relay.md](./vps-relay.md)**。

---

## 验证

```bash
# 主机的 Tailscale 状态
tailscale status

# 跨设备 ping
tailscale ping <对方主机名 或 100.x IP>
```

如果 `tailscale ping` 显示 `via DERP`，说明 P2P 没握上。可以试关掉 IPv6、换网络环境。

---

## 常见踩坑

| 症状 | 原因 |
|---|---|
| 显示 100.x 但 RustDesk 连不上 | 主机端没启用"直接 IP 访问" → 看 platform/windows.md step 3 或 platform/mac.md |
| 国内访问 DERP 慢 | 切到自建 VPS 中继 → vps-relay.md |
| 公司网络挡 WireGuard UDP | Tailscale 会自动 fallback HTTPS over 443，但慢一些 |
