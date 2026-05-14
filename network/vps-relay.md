# network / vps-relay.md

> 进阶方案 · 自建 RustDesk 中继 · 更稳更隐私 · ~30 ¥/月。

## 它的优势

| 维度 | Tailscale DERP | 自建中继 |
|---|---|---|
| 延迟稳定性 | 不可控（节点在境外）| **完全可控**（同城/同国） |
| 数据 | 经过 Tailscale 公司服务器（加密但过手）| **完全在你 VPS 上** |
| 成本 | 免费 | ~30 ¥/月（轻量服务器即可）|
| 配置难度 | 5 分钟 | 30 分钟 |

**适合**：长期重度使用 + 在意延迟稳定 + 数据自托管偏好。

**地理选址原则**：VPS 选**离你主要使用地最近**的可达节点。
- 深圳用户 → 广州 IDC（5-15 ms ping）
- 上海用户 → 上海 / 杭州
- 北方用户 → 北京 / 天津

---

## 主机端：装一台 RustDesk Server

任意 Linux VPS（1 CPU / 1 GB RAM 够），开放端口 21115-21119 (TCP+UDP)。

### 一键 docker-compose

```bash
mkdir -p ~/rustdesk-server && cd ~/rustdesk-server

cat > docker-compose.yml <<'EOF'
version: '3'
services:
  hbbs:
    image: rustdesk/rustdesk-server:latest
    container_name: hbbs
    command: hbbs -r <YOUR_VPS_IP_OR_DOMAIN>
    ports:
      - "21115:21115"
      - "21116:21116"
      - "21116:21116/udp"
      - "21118:21118"
    volumes:
      - ./data:/root
    restart: unless-stopped
  hbbr:
    image: rustdesk/rustdesk-server:latest
    container_name: hbbr
    command: hbbr
    ports:
      - "21117:21117"
      - "21119:21119"
    volumes:
      - ./data:/root
    restart: unless-stopped
EOF

# 启动
docker compose up -d

# 看日志确认起来
docker compose logs --tail=30
```

### 防火墙

```bash
# Ubuntu UFW
sudo ufw allow 21115:21119/tcp
sudo ufw allow 21116/udp
sudo ufw allow 21118/tcp

# CentOS firewalld
sudo firewall-cmd --permanent --add-port=21115-21119/tcp
sudo firewall-cmd --permanent --add-port=21116/udp
sudo firewall-cmd --reload
```

### 拿 Key

```bash
# 看 hbbs 的公钥（这是客户端要填的 Key）
cat ~/rustdesk-server/data/id_ed25519.pub
```

---

## 客户端：填中继配置

每台 RustDesk 客户端（Mac / Win / 手机）都填：

| 字段 | 内容 |
|---|---|
| ID 服务器 | 你 VPS 的 IP 或域名（不带端口）|
| 中继服务器 | 同 ID 服务器 |
| Key | 上面 `cat id_ed25519.pub` 的内容（一行字符串）|

填入位置：
- Mac/Win: RustDesk → 设置 → 网络 → 解锁 → 填三栏
- iOS/Android: 右上 ⚙️ → ID/中继服务器

填完 → 应用 → 重启 RustDesk。

---

## 验证

```bash
# VPS 上看 hbbs 日志
docker logs hbbs --tail 50

# 客户端连接时会出现握手日志
# `New connection from ...`
```

---

## 安全 / 维护

- **Rotate Key**：删 `data/` 下 `id_ed25519*` 文件，重启 hbbs 会生成新 Key。所有客户端要重新填。
- **限 IP 访问**（可选）：VPS 防火墙加白名单。
- **HTTPS Key 中转**：不建议把 Key 通过 IM 明文发给客户端，用 1Password / Bitwarden 这类密码管理。
- **监控**：装 `docker stats` 或 cAdvisor 看负载。轻度使用 1 CPU/1 GB 完全够。

---

## 常见踩坑

| 症状 | 原因 |
|---|---|
| 客户端显示"key mismatch" | Key 填错，或 server 重启后 key 变了 |
| 连接慢但能连 | DNS 解析慢，把 ID 服务器从域名改成 IP |
| iOS 偶尔连不上 | iOS RustDesk 对 UDP 21116 敏感，确认 VPS UDP 端口真的开了 |
| docker compose up 失败 | 旧版 docker-compose v1 命令是 `docker-compose up` 不是 `docker compose` |
