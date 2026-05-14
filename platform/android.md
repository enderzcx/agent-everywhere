# platform / android.md

> Android 手机 / 平板作客户端。

## 步骤

### 1. 装 RustDesk

- 应用商店搜 **RustDesk** 装（国行通过华为/小米/OPPO/vivo 等应用市场）
- 或 GitHub releases 下 .apk: https://github.com/rustdesk/rustdesk/releases

> Agent 注意：Android 装 apk 涉及"允许未知来源"GUI 操作，请用户配合。

### 2. 给权限

首次启动会弹：
- 屏幕投影 / Media Projection（如果你要被反控）→ 拒
- 通知权限 → 允许（远控时显示状态条）
- 后台运行 → 在系统设置里给 RustDesk 开"无限制电池使用"

### 3. 中继 + 连接

同 iOS 流程：

- 右上 ⚙️ → ID/中继服务器 → 填中继 + Key
- 主界面 → 远程 ID 填主机 ID 或 IP → 连
- 输永久密码

### 4. 横屏体验

会话内顶部菜单 → 屏幕方向 → 横屏。或物理转手机 + 关掉系统自动旋转锁。

---

## 验证

- 主机桌面显示 ✓
- 单指拖动 = 鼠标移动 ✓
- 双指滚动 = 滚轮 ✓
- 长按 = 右键 ✓

---

## 常见踩坑

| 症状 | 原因 |
|---|---|
| 杀后台 | MIUI / EMUI / Color OS 杀进程激进 → 给 RustDesk "锁后台" / "允许自启" |
| 网络切换 4G ↔ WiFi 时断开 | 正常。Tailscale 客户端开着可以平滑过渡 |
| 软键盘按 Ctrl 找不到 | 部分软键盘没物理 Ctrl。RustDesk 会话内左下角"键盘"图标里有 Ctrl/Alt 触发按钮 |
