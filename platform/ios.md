# platform / ios.md

> iPhone / iPad 作客户端连主机。

## 步骤

### 1. 装 RustDesk

App Store 搜 **RustDesk Remote Desktop**（官方） → 装。

> Agent 注意：iOS 装 app 是 GUI 操作，你做不了。请用户去 App Store 装完后回报。

### 2. 添加中继配置（如果主机用了自建中继）

打开 RustDesk app → 右上角 ⚙️ → **ID/中继服务器** → 填三栏：

| 字段 | 内容 |
|---|---|
| ID 服务器 | 你主机 RustDesk 里设的同一个 (例 `relay.yoursite.com`) |
| 中继服务器 | 通常和 ID 服务器同地址 |
| Key | 主机端 RustDesk → 设置 → 网络 → 显示的那串 |

如果主机用 Tailscale 不用自建中继，**跳过这一步**，直接用 100.x.x.x IP 连。

### 3. 连接主机

主界面 **远程 ID** 框：

- LAN 内：填主机的 LAN IP（如 `192.168.31.46`） — 需主机端开了"直接 IP 访问"
- Tailscale：填主机的 100.x IP
- 中继：填主机的 9 位 ID（在主机端 RustDesk 主界面显示）

输完点 → 输永久密码 → 连。

### 4. 横屏体验更好

iOS RustDesk 默认竖屏，但远控 Mac/Win **横屏**是landscape orientation，**手机也转横屏**画面占比最大。

或：会话内 → 设置 → "屏幕方向" → 锁定横屏。

---

## 验证

- 看到主机桌面 ✓
- 触屏能模拟鼠标 ✓
- 软键盘弹出能输字 ✓

---

## 常见踩坑

| 症状 | 原因 |
|---|---|
| 连不上但电脑能连 | iOS 4G/5G 网络不通 LAN IP，必须用中继或 Tailscale |
| 文字输入不响应 | 主机端没勾"键盘"选项里的相关开关 |
| 一会儿就断 | iOS 后台杀进程。让 RustDesk 留在前台 |
| 触屏点击太敏感 | 会话设置里切换"触屏模式 / 鼠标模式" |
