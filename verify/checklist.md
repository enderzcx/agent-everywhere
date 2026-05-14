# verify / checklist.md

> Agent 用这个清单自检装得对不对。逐项跑，每一项都给用户报状态。

## 1 · 主机端 RustDesk 启动了

```bash
# Mac
pgrep -fl RustDesk

# Windows PowerShell
Get-Process | Where-Object ProcessName -like "*rustdesk*"

# Linux
pgrep -fl rustdesk
```

应该看到至少一个进程。

## 2 · 监听端口可用

```bash
# Mac/Linux
lsof -nP -iTCP -sTCP:LISTEN | grep -i rustdesk

# Windows
Get-NetTCPConnection | Where-Object { $_.LocalPort -in 21115,21116,21117,21118,21119 -and $_.State -eq 'Listen' }
```

主机端应该至少有 21118 在 LISTEN。

## 3 · 主机能 ping（LAN 验证）

从另一台同 LAN 设备：

```bash
ping <主机 LAN IP>
```

应该有响应。如果 ping 不通：
- 主机防火墙挡 ICMP？正常，但 TCP/UDP 端口可能也挡。先检查主机防火墙
- 同 WiFi 是隔离的？切到有线 / 公司网络可能开了"AP 隔离"

## 4 · 主机 ID 拿到

打开主机端 RustDesk，主界面顶上一串 **9 位数字**（如 `220 107 425`）—— 这是中继模式的 ID。

或者：启用"直接 IP 访问"后，会显示 `192.168.x.x:21118` 形式的 LAN 地址。

## 5 · 客户端能连

最简单的连通性测试：

1. 客户端 RustDesk 主界面输 ID（或 LAN IP / 100.x Tailscale IP）
2. 输永久密码
3. **能看到主机桌面 = ✅**

## 6 · 键盘 / 剪贴板 / 文件传输

连上后逐项测：

| 测什么 | 怎么测 |
|---|---|
| 键盘基本 | 在主机 app 里打几个字看响应 |
| Cmd/Ctrl 翻译（Win 控 Mac）| 主机端 Mac app 里按 Ctrl+C 看能不能复制（需 RustDesk 会话设置勾"交换 Ctrl 和 Cmd"）|
| 剪贴板 | 主机复制一段文字 → 客户端粘贴；反向同样 |
| 文件传输 | RustDesk 会话顶部菜单 → "文件传输" / "File Transfer" |
| 截图 | 客户端用截图工具截屏（截到的是主机画面）|

## 7 · 不睡眠

```bash
# Mac
pmset -g | grep sleep

# Windows
powercfg /q | findstr "Sleep idle timeout"
```

- Mac: `sleep` 应该是 0
- Windows: 应该是 0

## 8 · 中继 / Tailscale 状态（如果用了）

```bash
# Tailscale
tailscale status

# 自建中继 hbbs 日志
docker logs hbbs --tail 20
```

---

## 常见踩坑

| 症状 | 排查 |
|---|---|
| 全屏黑 | Mac 没给屏幕录制权限 |
| 键鼠无响应 | Mac 没给辅助功能权限 |
| 输 LAN IP 显示 unsupported | 主机没启用"直接 IP 访问" |
| 中文输入法切不到 | 主机端先切好，远控只透传按键 |
| 连上一会儿断 | 主机睡了 → 跑 pmset |
| 网络稳定但画面卡 | 关闭硬解，或调低画质（会话设置 → 图像质量）|

---

## 自检完毕

如果所有项都过了：**输出"全部通过 ✓"给用户**，附 3 行最小可重复使用步骤。
