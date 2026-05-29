# 🧠 Diary OS

**你的日记，进化成操作系统。**

Diary OS 是一个开放框架。它将每日日记从零散的文字记录升级为分层级的自我认知系统：AI 与你对话式填日记 → 每周模式识别 → 每月趋势追踪 → 按需深度挖掘。

设计哲学来自 [Karpathy 的 LLM Wiki 架构](https://github.com/karpathy/LLM-Wiki)：一个核心协议 + 可插拔分析模块，人人都可以定制自己的版本。

---

## 快速开始

```bash
git clone https://github.com/your-username/diary-os
# 用 Obsidian 打开这个目录
# 修改 modules/manifest.json 开关功能
# 开始写日记
```

### 前置条件

- [Obsidian](https://obsidian.md/)（推荐，但不是必须，任何 Markdown 编辑器都可）
- 一个 AI 客户端（Claude / ChatGPT 等）— 读取 CLAUDE.md 即可接管行为

### 推荐插件（可视化核心）

装完 Obsidian 后，社区插件搜索安装：

| 插件 | 用途 | 必装 |
|------|------|------|
| **Dataview** | 动态查询日记数据，自动生成统计表格 | ✅ 必须 |
| **Charts** (by Tim Peters) | Dataview 数据渲染为柱状图/折线图/饼图 | ⭐ 强烈推荐 |
| **Calendar** | 日历视图，一眼看出哪天写了日记 | 👍 推荐 |

安装后只需把 `templates/仪表盘模板.md` 复制到 `user/wiki/index.md`，即可拥有实时更新的仪表盘。

### 你的第一次使用

```
你：「写日记」

→ AI 读取 manifest.json 确认启用模块
→ AI 读取 人格定义.md 加载人格设定（可自定义）
→ AI 读取 core/日记格式标准.md 确认字段规范
→ AI 扫描最近日记，用跟进话题开场
→ AI 逐项提问，你口述，AI 填充
→ 写入 user/raw/YYYY-MM-DD.md
→ 如有模块相关素材，通知你
```

---

## 架构一览

```
diary-os/
├── CLAUDE.md             ← AI 行为协议（框架核心）
├── 人格定义.md            ← AI 人格设定（写日记时加载，可自定义）
├── core/                 ← 引擎标准（接口契约）
│   ├── 日记格式标准.md
│   ├── 工作流协议.md
│   └── 模块开发指南.md
├── modules/              ← 可插拔分析模块
│   ├── manifest.json     ← 开关
│   ├── 心理分析/          ← 情绪追踪 + 模式识别
│   ├── 战略推演/          ← 职业/人生方向沙盘
│   ├── 闪念孵化/          ← 灵感捕捉 + 深化
│   └── 复利见证/          ← 跨时间成长对比
├── templates/            ← 初始化模板
├── user/                 ← 你的数据（.gitignore）
    ├── raw/              ← 日记原文
    ├── wiki/             ← 分析输出
    │   ├── weekly/
    │   ├── monthly/
    │   ├── syntheses/
    │   └── entities/
    └── 沙盘/             ← 战略推演
```

---

## 层级深化

| 层级 | 目录 | 粒度 | AI 做的事 |
|------|------|------|-----------|
| **L0 原始层** | `user/raw/` | 每天 | 你口述，AI 结构化填充 |
| **L1 周模式** | `user/wiki/weekly/` | 每周 | 扫描模式、情绪分布 |
| **L2 月趋势** | `user/wiki/monthly/` | 每月 | 趋势追踪、缓慢演变 |
| **L3 综合层** | `user/wiki/syntheses/` | 按需 | 跨时段深度挖掘 |
| **L4 概念层** | `user/wiki/entities/` | 持续 | 反复出现的主题积累 |

---

## 实时仪表盘

安装 Dataview 后，`user/wiki/index.md` 会自动渲染：

```
📊 本周概览          📈 情绪趋势           ✅ Todo 统计
┌────────────────┐  ┌────────────────┐   ┌────────────────┐
│ 写了 5/7 天     │  │ 😊😊😊😊😊        │   │ 总计 12 个      │
│ 情绪 😊 占 60%  │  │ 😐😐😐             │   │ 完成 8 个       │
│ 能量 3.8/5     │  │ 😞                 │   │ 完成率 67%     │
└────────────────┘  └────────────────┘   └────────────────┘
```

参考 `templates/仪表盘模板.md`。

---

## 定制你的版本

```bash
# 关闭不需要的模块
编辑 modules/manifest.json → enabled 数组

# 调整 AI 人格（对话风格 + 提问节奏）
编辑 人格定义.md

# 修改追问话术
编辑 modules/XXX/prompts/追问话术.md

# 创建新模块
参考 templates/创建新模块.md
```

---

## 项目哲学

- **用户拥有数据** — `user/` 目录永远属于你，迁移自由
- **协议固定，分析可插拔** — CLAUDE.md + core/ 是固件，modules/ 是 App Store
- **AI 是工具，不是主人** — AI 追问是为了帮你深度思考，不是为了收集数据
- **长期主义** — 系统的真正价值在 6 个月、1 年、3 年后

---

MIT License

