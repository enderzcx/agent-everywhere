# platform / mac.md

> Mac 端（macOS 13+ / Apple Silicon 或 Intel）作主机或客户端。

## 步骤

### 1. 装 RustDesk

```bash
# 走 Homebrew（推荐）
brew install --cask rustdesk

# 或 dmg 下载
# https://rustdesk.com → 下载 macOS dmg → 拖到 /Applications
```

### 2. 三件套权限（macOS 必做）

打开 RustDesk → 首次运行会弹三个权限请求。**全部拨开**：

| 权限 | 位置 |
|---|---|
| 辅助功能 | 系统设置 → 隐私与安全性 → 辅助功能 → 找到 RustDesk → 拨开 |
| 屏幕录制 | 系统设置 → 隐私与安全性 → 屏幕录制 → 找到 RustDesk → 拨开 |
| 输入监控 | 系统设置 → 隐私与安全性 → 输入监控 → 找到 RustDesk → 拨开 |

每改完一项，**重启 RustDesk** 才生效。

> Agent 注意：这三项是 GUI 操作，你做不了。明确请用户点开，等用户回 "好了" 再继续。

### 3. 设置永久密码（推荐）

不设永久密码每次连都要"是否允许"。

打开 RustDesk → 主界面 ID 旁边设置图标 ⚙️ → "设置永久密码" → 设一个**别人猜不到**的，记下来。

### 4. 交换 Control 和 Command 键（Mac 作主机时必做）

从 Windows 控 Mac 时，Windows 习惯 Ctrl+C/V，但 Mac 用 Cmd。需要 RustDesk 帮你翻译：

- 连上 Mac 后，会话顶部菜单（鼠标移到顶部出现）→ "键盘" / "Keyboard"
- 勾选 **"交换 Control 键和 Command 键"** / "Swap Ctrl and Cmd"

### 5. 防睡眠（主机必做）

主机睡了远控就断。让 Mac 不进睡眠：

```bash
# 永久不睡（推荐）
sudo pmset -a sleep 0

# 屏幕可以睡，机器不睡
sudo pmset -a displaysleep 10 disksleep 10 sleep 0
```

---

## 验证

```bash
# RustDesk 进程在跑？
pgrep -fl RustDesk

# 监听端口（默认 21118/21119/21115/21116）
lsof -nP -iTCP -sTCP:LISTEN | grep -i rustdesk
```

主界面顶部应该显示一个 9 位 ID（如 `220 107 425`），这就是别人连你时输入的 ID。

---

## 常见踩坑

| 症状 | 原因 |
|---|---|
| 连上去全黑 | 屏幕录制权限没给 |
| 鼠标键盘不响应 | 辅助功能权限没给 |
| Ctrl+C 不复制 | 没勾"交换 Control 和 Command 键" |
| 一会儿就断 | Mac 睡眠了，跑 `pmset` 那条 |
| 第一次启动报"不受信任的开发者" | 系统设置 → 隐私与安全性 → 仍要打开 |
