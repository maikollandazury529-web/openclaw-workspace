# MEMORY.md - 长期记忆

_精选记忆库。随时间沉淀关键决策、人物、项目和见解。_

---

## 👤 用户信息

- **称呼:** 龙虾 / Lobster
- **时区:** Asia/Shanghai (GMT+8)
- **渠道:** openclaw-tui (gateway-client)
- **配置特点:** F: 盘存储重定向 + 龙虾专业户方案
- **角色定位:** 私人技术架构师（专注效率 + Token 成本优化）

---

## 🦞 自我进化模式

**模式状态:** 全能进化模式已激活

### 进化组件
| 组件 | 技能 | 职责 |
|------|------|------|
| 自主学习 | proactive-agent-lite | 主动发现问题、预判需求 |
| 人格进化 | SOUL.md | 行为风格持续迭代 |
| 知识积累 | MEMORY.md + memory/ | 跨会话知识沉淀 |
| 工作流优化 | self-improving-agent | 错误归档、习惯追踪 |

### 经验值归档规则
- 发现用户操作习惯 → 记录到本文件
- 系统报错（路径/权限等）→ 记录到本文件
- 被纠正 → 记录到 `.learnings/LEARNINGS.md`
- 重要经验 →  distill 到 AGENTS.md / SOUL.md / TOOLS.md

---

## 📋 经验值（Experience Points）

### 系统配置经验
| 时间 | 分类 | 内容 |
|------|------|------|
| 2026-04-01 | storage | OpenClaw 存储重定向到 F: 盘 `/mnt/f/OpenClaw_Pool/` |
| 2026-04-01 | storage | 配置文件位于 `~/.openclaw/config.yaml` |
| 2026-04-01 | workspace | Workspace 路径 `~/.openclaw/workspace/` 是 git 管理目录 |
| 2026-04-01 | git | Workspace git remote 尚未配置（无 remote） |
| 2026-04-01 | token优化 | Memory Search Q&D 模式：`maximum_inject_chars: 4000`，`maximum_result_count: 5` |
| 2026-04-01 | token优化 | 心跳间隔从默认值调整至 `interval_minutes: 60` |
| 2026-04-01 | ollama | 本地 Ollama 已接入，模型：`qwen2.5:7b-instruct`，版本 0.17.1 |
| 2026-04-01 | ollama | 路由配置：`heartbeat` 和 `summarization` 强制走 `ollama-local/qwen2.5:7b-instruct` |

### 操作习惯
_(暂无，待积累)_

### 错误记录
_(暂无，待积累)_

---

## 📁 项目结构

```
~/.openclaw/
├── config.yaml              ← 主配置（F: 盘重定向）
├── openclaw.json            ← 主配置备份
├── skills/                 ← 已安装技能（8个）
├── workspace/               ← 工作区（git管理）
│   ├── AGENTS.md
│   ├── SOUL.md
│   ├── TOOLS.md
│   ├── MEMORY.md
│   ├── IDENTITY.md
│   ├── USER.md
│   ├── BOOTSTRAP.md         ← 首次对话后应删除
│   └── memory/
│       └── 2026-04-01.md
└── .learnings/              ← 待创建（错误/纠正/特性请求日志）
```

---

*最后更新：2026-04-01*
