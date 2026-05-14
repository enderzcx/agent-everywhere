# platform / windows.md

> Windows 端作主机或客户端。Linux 用户也参考这份（备注段）。

## 步骤

### 1. 装 RustDesk

```powershell
# winget（推荐）
winget install --id RustDesk.RustDesk -e --accept-package-agreements --accept-source-agreements

# 或 scoop
scoop install rustdesk

# 或 .exe 安装包
# https://rustdesk.com → 下载 Windows exe → 双击装
```

### 2. 防火墙

Windows 装完通常会弹防火墙允许。如果跳过了：

```powershell
# 查找 RustDesk 防火墙规则
Get-NetFirewallRule -DisplayName "*rustdesk*" -ErrorAction SilentlyContinue

# 如果没有，添加（需管理员）
New-NetFirewallRule -DisplayName "RustDesk" -Direction Inbound -Program "C:\Program Files\RustDesk\rustdesk.exe" -Action Allow
```

### 3. 启用直接 IP 访问（重要）

默认 RustDesk 只用 9 位 ID 连。**LAN 直连**需要单独开关：

- 打开 RustDesk → 顶部 **设置** → 左侧 **安全**
- 滚到底，找 **"启用直接 IP 访问"** → 拨开（如果你在新版本里看不到这条，看下方 trouble-shoot）

启用后，主界面会显示 `192.168.x.x:21118` 形式的 LAN 地址。

### 4. 设置永久密码

同 Mac：主界面 ID 旁边 ⚙️ → "设置永久密码"。

### 5. 防睡眠（主机必做）

```powershell
# 永不睡眠（电源 + 屏幕，仅 AC 电源）
powercfg -change -standby-timeout-ac 0
powercfg -change -monitor-timeout-ac 0
```

### 6. （可选）从 Win 控 Mac 时的键盘修正

如果你不想在 Mac 端勾"交换 Ctrl 和 Cmd 键"，可以在 Win 端用 AutoHotkey 在 RustDesk 窗口内翻译 Ctrl+C → Cmd+C：

```ahk
; NoMachine-CtrlCmd.ahk
#Requires AutoHotkey v2.0
#SingleInstance Force

#HotIf WinActive("ahk_exe nxplayer.bin") or WinActive("ahk_exe rustdesk.exe")
^c::Send "{Ctrl up}#c"
^v::Send "{Ctrl up}#v"
^x::Send "{Ctrl up}#x"
^a::Send "{Ctrl up}#a"
^z::Send "{Ctrl up}#z"
^s::Send "{Ctrl up}#s"
^t::Send "{Ctrl up}#t"
^w::Send "{Ctrl up}#w"
#HotIf
```

存到 `%USERPROFILE%\Startup\` 或开机自启文件夹即可（`shell:startup` 在 Win+R 里打开找到路径）。

但**推荐先在 Mac 端勾翻译**，不用装 AHK。

---

## Linux 备注

```bash
# Ubuntu/Debian: 下载 .deb
# https://github.com/rustdesk/rustdesk/releases
sudo dpkg -i rustdesk-*.deb || sudo apt-get install -f

# 或 Flatpak
flatpak install flathub com.rustdesk.RustDesk
```

防睡眠：
```bash
systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

---

## 验证

```powershell
# RustDesk 进程
Get-Process | Where-Object ProcessName -like "*rustdesk*"

# 监听端口
Get-NetTCPConnection | Where-Object { $_.LocalPort -in 21115,21116,21117,21118,21119 -and $_.State -eq 'Listen' }
```

---

## 常见踩坑

| 症状 | 原因 |
|---|---|
| 连不上 | 防火墙没放行 → 跑 step 2 命令 |
| 输 LAN IP 显示"unsupported" | 没启用"直接 IP 访问"开关 → step 3 |
| 远控时输入法切不出中文 | 主机端先把输入法切好，远控只发原始按键 |
| 看视频卡 | 关闭"硬件解码" 或换"软件解码"试一下 |
