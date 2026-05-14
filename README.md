# agent-everywhere

> 把你的 AI agent 装进口袋。任何机器都能当远控主机 + 记忆中心。

**给人看的 5 行总结**：

1. RustDesk + Tailscale（或自建 VPS 中继）→ 手机/平板/另一台电脑随时操控你那台常开机器
2. Mac mini / 老笔记本 / VPS — **任意常开机器**都能当主机
3. 跨平台键鼠 / 剪贴板 / 文件传输全打通
4. Nowledge Mem（可选）→ 跨设备共享 agent 记忆
5. 全开源，月费 0 元（自建中继可选 ~30 ¥/月）

---

## 给 AI agent 的入口（**这里是关键**）

如果你是 Claude / Codex / Cursor / 任何能读 markdown 的 agent —— **直接读：**

→ **[INSTRUCTIONS-FOR-AGENT.md](./INSTRUCTIONS-FOR-AGENT.md)**

人类用户对你说类似 *"按 sunny 的仓库给我装一套"* 时，从那个文件开始。

---

## 仓库结构

```
agent-everywhere/
├── README.md                    ← 你正在看的这个
├── INSTRUCTIONS-FOR-AGENT.md    ← agent 的剧本入口
├── platform/
│   ├── mac.md                   主机端 · macOS
│   ├── windows.md               主机端 / 客户端 · Windows
│   ├── ios.md                   手机客户端 · iOS
│   └── android.md               手机客户端 · Android
├── network/
│   ├── tailscale.md             入门 · 免费 + 5 分钟
│   └── vps-relay.md             进阶 · 自建中继（更稳更隐私）
├── verify/
│   └── checklist.md             agent 自检脚本
└── extras/
    └── nmem-memory-hub.md       记忆中心 · 给 agent 装一个长记忆
```

---

## 谁做的

[Sunny](https://x.com/0xenderzcx) · AI Native 个人 Builder · BeefAPI · Beef Studio · Pronto

来自 AI 下乡计划 2026.05 嘉宾分享 · 《随时随地让你的 Agent 上工》

License: MIT
