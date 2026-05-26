# Oh My Trae

> Trae 生态增强工具集 — 数据库解密、记忆迁移、源码定制、Solo 魔改。

## 🔧 工具矩阵

| 项目 | 一句话描述 | 技术栈 | 状态 |
|------|-----------|--------|------|
| 🔓 **[trae-db-decrypt](https://github.com/oh-my-trae/trae-db-decrypt)** | Trae CN SQLCipher 4 数据库解密 + Token 分析 | Python | ✅ 可用 |
| 💾 **[trae-to-claude-mem](https://github.com/oh-my-trae/trae-to-claude-mem)** | 将 Trae 聊天记录批量导入 Claude-Mem | Python | ✅ 可用 |
| 🛠️ **[trae-unlock](https://github.com/oh-my-trae/trae-unlock)** | Trae IDE 源码定制框架（自动确认/续接/绕过） | PowerShell / JS | ✅ v4 已验证 |
| 🤖 **[trae-solo-unlock](https://github.com/oh-my-trae/trae-solo-unlock)** | TRAE SOLO CN 魔改 — Gateway + MCP Tools | TypeScript / Go / Node | 🚧 实验性 |

## 🔄 数据流

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  trae-db-decrypt │ ──▶ │ trae-to-claude-mem│ ──▶ │   claude-mem    │
│  (解密数据库)     │     │  (导入记忆)        │     │  (记忆系统)      │
└─────────────────┘     └──────────────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│   trae-unlock   │
│  (源码补丁解锁)  │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ trae-solo-unlock│
│ (Solo Gateway)  │
└─────────────────┘
```

## 🚀 快速开始

- 解密数据库 → [trae-db-decrypt](https://github.com/oh-my-trae/trae-db-decrypt)
- 导入记忆 → [trae-to-claude-mem](https://github.com/oh-my-trae/trae-to-claude-mem)
- 解锁 Agent → [trae-unlock](https://github.com/oh-my-trae/trae-unlock)
- Solo 魔改 → [trae-solo-unlock](https://github.com/oh-my-trae/trae-solo-unlock)

## 🏷️ Topics

搜索 [`topic:oh-my-trae`](https://github.com/search?q=topic%3Aoh-my-trae&type=repositories) 发现所有相关仓库。

## 📄 许可证

所有项目均采用 **MIT License** 开源。

---

*技术探索项目，仅供学习研究。*
