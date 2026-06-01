
# 🧠 Life_Daliy_OS

**你的日记，进化成操作系统。**

Life_Daliy_OS 是一个开放框架。它将每日日记从零散的文字记录升级为分层级的自我认知系统：AI 与你对话式填日记 → 每周模式识别 + 闪念聚合 → 每月趋势追踪 → 按需深度挖掘。

设计哲学来自 [Karpathy 的 LLM Wiki 架构](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)：一个核心协议 + 可插拔分析模块，人人都可以定制自己的版本。

---

## 快速开始

```bash
git clone https://github.com/iddingszhz/Life_Daliy_OS
# 用 Obsidian 打开这个目录
# 修改 modules/manifest.json 开关功能
# 开始写日记
```

### 前置条件

- [Obsidian](https://obsidian.md/)（推荐，但不是必须，任何 Markdown 编辑器都可）
- 一个 AI 客户端（Claude / ChatGPT / Opencode 等）— 读取 CLAUDE.md 即可接管行为

### 推荐插件（可视化核心）

装完 Obsidian 后，社区插件搜索安装：

| 插件 | 用途 | 必装 |
|------|------|------|
| **Dataview** | 动态查询日记数据，自动生成统计表格 | ✅ 必须 |
| **Charts** (by Tim Peters) | Dataview 数据渲染为柱状图/折线图/饼图 | ⭐ 强烈推荐 |
| **Calendar** | 日历视图，一眼看出哪天写了日记 | 👍 推荐 |
| **Excalidraw** | 闪念主题图谱可视化 | 👍 推荐 |

安装后只需把 `templates/仪表盘模板.md` 复制到 `user/wiki/index.md`，即可拥有实时更新的仪表盘。

### 你的第一次使用

```
你：「写日记」

→ AI 读取 人格定义.md + manifest.json
→ AI 按日记模板逐项提问（一次一问）
→ 你口述，AI 填充，写入 user/raw/YYYY-MM-DD.md
```

---

## 架构一览

```
Life_Daliy_OS/
├── CLAUDE.md                  ← AI 行为协议（框架核心）
├── 人格定义.md                ← AI 人格设定（覆盖语气/追问风格/共情边界）
├── core/                      ← 引擎标准（接口契约）
│   ├── 日记格式标准.md         ← YAML frontmatter + 章节结构
│   ├── 工作流协议.md           ← 各流程的触发条件与执行步骤
│   └── 模块开发指南.md
├── modules/                   ← 可插拔分析模块
│   ├── manifest.json          ← 全局开关
│   ├── 心理分析/               ← 情绪轨迹 + 心理模式识别
│   │   ├── module.md
│   │   ├── prompts/
│   │   └── templates/
│   ├── 战略推演/               ← 职业/人生方向沙盘
│   │   ├── module.md
│   │   ├── prompts/
│   │   └── templates/
│   ├── 闪念孵化/               ← 灵感捕捉 → 聚合 → 生命周期管理
│   │   ├── module.md
│   │   ├── prompts/
│   │   └── templates/
│   └── 复利见证/               ← 跨时间成长对比
│       ├── module.md
│       ├── prompts/
│       └── templates/
├── templates/                 ← 初始化模板
│   ├── 日记模板.md
│   ├── 创建新模块.md
│   └── 仪表盘模板.md
├── user/                      ← 你的数据（.gitignore）
│   ├── config/                ← 用户自定义配置（搜索源等）
│   ├── raw/                   ← 日记原文
│   ├── wiki/                  ← 分析输出
│   │   ├── weekly/            ← 周报（含闪念聚合）
│   │   ├── monthly/
│   │   ├── syntheses/
│   │   ├── entities/
│   │   ├── excalidraw/        ← 主题图谱 Excalidraw 文件
│   │   ├── 心理/
│   │   ├── 闪念/
│   │   └── 复利/
│   └── 沙盘/                  ← 战略推演输出
└── .obsidian/                 ← Obsidian 配置（可选）
```

---

## 层级深化

| 层级 | 目录 | 粒度 | AI 做的事 |
|------|------|------|-----------|
| **L0 原始层** | `user/raw/` | 每天 | 你口述，AI 结构化填充 |
| **L1 周模式** | `user/wiki/weekly/` | 每周 | 模式识别 + 闪念聚合（主题聚类/碰撞/孵化/生命周期/图谱）|
| **L2 月趋势** | `user/wiki/monthly/` | 每月 | 趋势追踪、缓慢演变 |
| **L3 综合层** | `user/wiki/syntheses/` | 按需 | 跨时段深度挖掘（含搜索增强）|
| **L4 概念层** | `user/wiki/entities/` | 持续 | 反复出现的主题积累 |

---

## AI 三大原则

| 原则 | 内容 | 触发时机 |
|------|------|----------|
| **先读 manifest** | 读取 modules/manifest.json 确认启用模块 | 每次 session 启动 |
| **加载人格定义** | 读取 人格定义.md 加载语气/追问风格 | 写日记前 |
| **遇缺口自动搜索** | 调用 multi-search-engine 多源搜索对比 | 分析涉及方法论/方案时 |

---

## 闪念聚合 — 核心升级

闪念不再只是清单，而是完整的生命周期：

| 阶段 | 触发条件 | 输出 |
|------|----------|------|
| 收集 | 用户写日记 | 闪念清单 |
| 主题聚类 | 周报阶段 | 按意图分组，标记反复主题 |
| 碰撞时刻 | 周报阶段 | 矛盾/互补点 → 交叉思考 |
| 自动孵化触发器 | 同一主题 ≥3 次 | auto-flag「值得孵化」|
| 生命周期管理 | 30天未深化→降级 / 90天未出现→归档 |
| 主题图谱 | 周报阶段 | Excalidraw / Mermaid 关系图 |
| 搜索增强 | 涉及方法论类需求 | 多源搜索聚合，标注来源 |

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

## 模块管道

每个模块在被启用后，AI 会自动将日记原始数据路由到对应分析流程：

```
user/raw/ → 心理分析 → user/wiki/心理/
          → 战略推演 → user/沙盘/
          → 闪念孵化 → 周报闪念聚合 + 主题图谱
          → 复利见证 → user/wiki/复利/
```

模块内部结构一致：`module.md` 定义行为，`prompts/` 存放追问话术，`templates/` 存放输出模板。

---

## 定制你的版本

```bash
# 关闭不需要的模块
编辑 modules/manifest.json → enabled 数组

# 修改追问风格
编辑 modules/XXX/prompts/追问话术.md

# 配置搜索源
编辑 user/config/搜索源.md

# 创建新模块
参考 templates/创建新模块.md
```

---

## 安全提示

仓库中可能包含 `.token` 等敏感文件。**不要将任何密钥、Token 提交到 GitHub**。建议在 `.gitignore` 中添加：

```
.token
*.token
```

---

## 项目哲学

- **用户拥有数据** — `user/` 目录永远属于你，迁移自由
- **协议固定，分析可插拔** — CLAUDE.md + core/ 是固件，modules/ 是 App Store
- **AI 是工具，不是主人** — AI 追问是为了帮你深度思考，不是为了收集数据
- **即插即用** — 改 `modules/manifest.json` 即可开关功能，无需修改协议
- **长期主义** — 系统的真正价值在 6 个月、1 年、3 年后

---

MIT License
