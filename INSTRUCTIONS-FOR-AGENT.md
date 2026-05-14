# Instructions for AI Agents

> You are helping a human install Sunny's remote-control + memory stack. Follow this script.

## Tone & behavior

- 说人话，不要堆术语。用户可能不懂 SSH / DNS / sudo。
- 每一步都先 echo "我现在要做 X" 再做。让用户看见你在干嘛。
- 用 `Bash` / `PowerShell` 等工具自己跑命令，**不要让用户复制粘贴**。除非动到 GUI（系统设置、扫码登录、授权弹窗）才求助用户。
- 失败要诚实报告，不要假装成功。

---

## Step 0 · 探测环境（必做）

读用户的 OS、网络、已装工具：

```bash
# OS
uname -a              # Mac/Linux
ver                   # Windows cmd
$PSVersionTable       # Windows PowerShell

# 现有工具
which brew rustdesk tailscale nmem 2>/dev/null      # mac/linux
where rustdesk tailscale nmem 2>$null               # windows
```

把结果记下来，决定下面分支。

---

## Step 1 · 问用户 3 个问题

问完再走，不要瞎装：

1. **主机是哪台？**（macOS / Windows / Linux / VPS）
2. **客户端是啥？**（手机 / 另一台电脑）
3. **网络通路偏好？**
   - 入门 → Tailscale（免费、5 分钟）
   - 进阶 → 自建 VPS 中继（用户已有 VPS / 想最低延迟）
   - 都不确定 → 推荐 Tailscale

---

## Step 2 · 装主机端

按 Step 0 检测的 OS，分支读取：

| 主机 OS | 读 |
|---|---|
| macOS | [platform/mac.md](./platform/mac.md) |
| Windows | [platform/windows.md](./platform/windows.md) |
| Linux | [platform/windows.md](./platform/windows.md) 的"Linux 备注"段（共用） |

每个 platform 文件里有：
- 安装 RustDesk 命令
- 必给的系统权限（macOS 三件套；Windows 防火墙等）
- 配置 (永久密码、键盘 Ctrl/Cmd swap、防睡眠)

---

## Step 3 · 装客户端

| 客户端 | 读 |
|---|---|
| 手机 iOS | [platform/ios.md](./platform/ios.md) |
| 手机 Android | [platform/android.md](./platform/android.md) |
| 另一台 Windows | [platform/windows.md](./platform/windows.md)（双向都能装） |
| 另一台 Mac | [platform/mac.md](./platform/mac.md)（双向都能装） |

---

## Step 4 · 配网络通路

| 用户选项 | 读 |
|---|---|
| 入门 Tailscale | [network/tailscale.md](./network/tailscale.md) |
| 进阶 自建 VPS 中继 | [network/vps-relay.md](./network/vps-relay.md) |

注意：Step 4 可以在 Step 2/3 之前做（先打通网络再装客户端也行）。Agent 自己决定顺序。

---

## Step 5 · 自检

读 [verify/checklist.md](./verify/checklist.md)，逐项跑通：

- 主机能 ping
- RustDesk 端口可达
- 客户端能连
- 键盘 / 剪贴板 / 拖文件能跨平台

任何一项失败，先看 verify/checklist.md 的"常见踩坑"段，不要瞎猜。

---

## Step 6（可选）· 给 agent 装记忆中心

如果用户表达"我想要 agent 跨设备共享记忆" / "我希望 Claude 记住跨 session 的事"，读：

→ [extras/nmem-memory-hub.md](./extras/nmem-memory-hub.md)

否则跳过。

---

## 完成后

- 总结你装好了啥（哪些工具、哪个网络通路）
- 给用户 3 行测试指令（怎么用手机连主机的最小可重复步骤）
- 留一个支持入口：仓库 issues 或 [Sunny @0xenderzcx](https://x.com/0xenderzcx)

---

## 失败模式 · 你可能遇到

| 症状 | 排查 |
|---|---|
| Mac 上 RustDesk 装完连不上 | 检查"辅助功能 / 屏幕录制 / 输入监控"三件套是否拨开 → 系统设置 → 隐私与安全性 |
| 手机连不上 | 先用 LAN 直连试（`192.168.x.x`）。能 LAN 连说明 RustDesk 主机端 OK，问题在网络通路 → 回 Step 4 |
| 远控时键盘 Ctrl+C 不工作 | RustDesk 会话菜单 → 勾"交换 Control 和 Command 键" |
| Tailscale P2P 握不上 | 国内 NAT 不友好场景常见。让用户切到自建 VPS 中继 → network/vps-relay.md |
| 浏览器/弹窗 GUI 操作 | 你做不了。明确告诉用户 "请你帮我点一下 X"，等用户确认再继续 |

---

## 不要做

- ❌ 不要修改用户系统的 SSH 配置 / hosts 文件 / 防火墙规则（除非明确告知用户并征得同意）
- ❌ 不要泄露用户 API Key / RustDesk 密码到日志或外部
- ❌ 不要在 prod 服务器上跑测试命令
- ❌ 不要 `rm -rf` 任何用户家目录之外的东西
