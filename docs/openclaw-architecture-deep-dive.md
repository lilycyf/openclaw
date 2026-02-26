# OpenClaw 架构深度解析

> 基于源码分析（`src/memory/`, `src/agents/`, `src/auto-reply/`）的技术文档

---

## 一、信息存储：如何存储、几层、哪些标签

### 1.1 存储形态：Text-based（非 Graph）

OpenClaw **不使用图数据库**，采用 **Markdown 文本 + SQLite 索引** 的混合架构：

```
┌─────────────────────────────────────────────────────────────────┐
│                       存储架构全景                                │
│                                                                   │
│  Layer 1: 文件系统（Source of Truth）                             │
│  ┌────────────────────────────────────────┐                       │
│  │  ~/.openclaw/workspace/                │                       │
│  │  ├── MEMORY.md          ← 长期精华记忆  │                       │
│  │  ├── memory/                           │                       │
│  │  │   ├── 2026-02-24.md  ← 日志(昨天)   │                       │
│  │  │   └── 2026-02-25.md  ← 日志(今天)   │                       │
│  │  ├── AGENTS.md / SOUL.md               │                       │
│  │  └── [其他工作区文件]                   │                       │
│  └────────────────────────────────────────┘                       │
│           ↓ 索引 & 向量化                                         │
│  Layer 2: SQLite 数据库                                           │
│  ┌────────────────────────────────────────┐                       │
│  │  ~/.openclaw/memory/<agentId>.sqlite   │                       │
│  │  ├── files     (文件元数据)             │                       │
│  │  ├── chunks    (文本块 + 向量)          │                       │
│  │  ├── chunks_fts (FTS5 全文索引)         │                       │
│  │  ├── chunks_vec (向量相似度索引)        │                       │
│  │  └── embedding_cache (嵌入缓存)        │                       │
│  └────────────────────────────────────────┘                       │
│           ↓ 切块单元                                               │
│  Layer 3: Chunk（文本片段）                                        │
│  ┌────────────────────────────────────────┐                       │
│  │  每个 Chunk ≈ 400 tokens（~1600字符）   │                       │
│  │  相邻 Chunk 有 80 tokens 重叠           │                       │
│  └────────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 标签（Labels / Tags）

系统使用 **`source`** 字段作为主要分类标签，只有两个值：

| source 值 | 含义 | 路径 |
|-----------|------|------|
| `"memory"` | 工作区 Markdown 文件 | `MEMORY.md`, `memory/**/*.md` |
| `"sessions"` | 会话记录 JSONL 文件 | `~/.openclaw/agents/<id>/sessions/*.jsonl` |

> 📁 源码：`src/memory/types.ts` — `MemorySource = "memory" | "sessions"`

### 1.3 三层结构的属性详解

#### Layer 1 — 文件系统层

```
文件属性（MemoryFileEntry）：
├── path: string        // 相对于工作区的路径
├── absPath: string     // 绝对路径
├── mtimeMs: number     // 修改时间戳（用于变更检测）
├── size: number        // 文件大小（字节）
└── hash: string        // 内容哈希（用于去重/增量更新）
```

**特殊文件语义：**
- `MEMORY.md` — 长期精华记忆，**仅在私密会话中加载**（evergreen，不做时间衰减）
- `memory/YYYY-MM-DD.md` — 日志文件，今天 + 昨天**启动时自动注入**，受时间衰减影响
- `SOUL.md` — AI 人格定义文件，若存在则强制遵循其中的语气/行为指导

#### Layer 2 — SQLite 索引层

```sql
-- 文件元数据表
CREATE TABLE files (
  path    TEXT PRIMARY KEY,   -- 相对路径
  source  TEXT DEFAULT 'memory', -- "memory" | "sessions"
  hash    TEXT NOT NULL,       -- 内容哈希
  mtime   INTEGER NOT NULL,    -- 修改时间戳
  size    INTEGER NOT NULL     -- 文件大小
);

-- 文本块表（核心）
CREATE TABLE chunks (
  id         TEXT PRIMARY KEY,  -- 唯一块ID
  path       TEXT NOT NULL,     -- 所属文件
  source     TEXT DEFAULT 'memory',
  start_line INTEGER NOT NULL,  -- 起始行（1-indexed）
  end_line   INTEGER NOT NULL,  -- 结束行
  hash       TEXT NOT NULL,
  model      TEXT NOT NULL,     -- 嵌入模型标识
  text       TEXT NOT NULL,     -- 原始文本内容
  embedding  TEXT NOT NULL,     -- JSON 编码的向量
  updated_at INTEGER NOT NULL
);

-- 向量相似度表（sqlite-vec 扩展）
-- chunks_vec: 存储 Float32 向量，支持余弦距离查询

-- 嵌入缓存表
CREATE TABLE embedding_cache (
  provider     TEXT NOT NULL,   -- openai | gemini | voyage | mistral
  model        TEXT NOT NULL,
  provider_key TEXT NOT NULL,   -- provider 配置指纹
  hash         TEXT NOT NULL,   -- chunk 内容哈希
  embedding    TEXT NOT NULL,
  dims         INTEGER,
  updated_at   INTEGER NOT NULL,
  PRIMARY KEY (provider, model, provider_key, hash)
);
```

#### Layer 3 — Chunk 切块层

```
Chunk 参数：
├── 目标大小：~400 tokens（≈ 1600 字符）
├── 相邻重叠：~80 tokens（≈ 320 字符）
└── 边界：保留行边界，不在行中间切断

Chunk 属性（MemoryChunk）：
├── startLine: number   // 1-indexed 起始行
├── endLine: number     // 1-indexed 结束行
├── text: string        // 文本内容
└── hash: string        // 内容哈希
```

---

## 二、信息读取：检索、筛选、追踪与 Reranking

### 2.1 检索全流程图

```
用户查询
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    memory_search / memory_get                    │
│                                                                   │
│  步骤1: 查询预处理                                                 │
│  ├── 清理空白字符                                                  │
│  └── (FTS-only 模式) extractKeywords() 多语言关键词提取            │
│       支持: EN/ZH/JA/KO/ES/PT/AR 停用词过滤                       │
│                                                                   │
│  步骤2: 并行检索（Hybrid Search）                                  │
│  ┌─────────────────┐      ┌──────────────────────────────┐       │
│  │  向量检索         │      │  BM25 关键词检索               │       │
│  │  余弦相似度        │      │  FTS5 全文搜索                 │       │
│  │  embedding model  │  +  │  buildFtsQuery() AND 逻辑      │       │
│  └─────────────────┘      └──────────────────────────────┘       │
│          ↓                           ↓                            │
│  candidates = min(200, maxResults × candidateMultiplier)          │
│                                                                   │
│  步骤3: 混合融合 mergeHybridResults()                             │
│  score = vectorWeight × vectorScore + textWeight × textScore      │
│  默认权重: 向量 0.7 | 关键词 0.3                                   │
│                                                                   │
│  步骤4: 时间衰减（可选）                                            │
│  score × e^(-λ × ageInDays)  halfLife 默认 30天                   │
│  仅对 memory/YYYY-MM-DD.md 有效，MEMORY.md 永不衰减                │
│                                                                   │
│  步骤5: 分数过滤                                                   │
│  score >= minScore (默认 0.35)                                     │
│                                                                   │
│  步骤6: MMR 重排（可选，默认关闭）                                  │
│  MMR = λ × relevance - (1-λ) × max_similarity_to_selected         │
│  默认 λ=0.7，使用 Jaccard 词元相似度                               │
│                                                                   │
│  步骤7: 截断返回 maxResults 条（默认 6 条）                        │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
返回 MemorySearchResult[]
{ path, startLine, endLine, score, snippet }
```

### 2.2 关键参数一览（均可配置）

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `maxResults` | **6** | 最终返回结果数 |
| `minScore` | **0.35** | 最低分数阈值（0~1） |
| `candidateMultiplier` | configurable | 检索候选数 = maxResults × 此值，上限200 |
| `hybrid.enabled` | true | 是否启用混合检索 |
| `hybrid.vectorWeight` | **0.7** | 向量搜索权重 |
| `hybrid.textWeight` | **0.3** | BM25 关键词权重 |
| `mmr.enabled` | **false** | 是否启用 MMR 重排 |
| `mmr.lambda` | **0.7** | MMR 相关性/多样性平衡（1=纯相关性） |
| `temporalDecay.enabled` | **false** | 是否启用时间衰减 |
| `temporalDecay.halfLifeDays` | **30** | 时间衰减半衰期（天） |

> 📁 源码：`src/agents/memory-search.ts` L90-94

### 2.3 追踪深度：一次（1 hop）

Memory 检索是**单次平铺查询**，没有多跳图遍历：

```
查询 → 向量 + BM25 并行检索 → 混合排名 → 返回
```

- **没有**递归追踪 / 图展开 / 二次检索
- 每次 `memory_search` 是独立的单次查找
- 如需更深入，AI 可以多次调用 `memory_get` 精确读取特定行范围

### 2.4 Source 过滤

```typescript
// 通过 source 字段过滤，SQL 示例：
WHERE source IN ('memory', 'sessions')
// 或仅限 memory：
WHERE source = 'memory'
```

默认只搜索 `"memory"` 来源，可通过 `agents.defaults.memorySearch.sources` 配置添加 `"sessions"`。

### 2.5 Reranking 机制（MMR）

MMR (Maximal Marginal Relevance) 基于 **Jaccard 词元相似度** 实现去重重排：

```
MMR Score = λ × normalized_relevance - (1-λ) × max_jaccard_similarity_to_selected
```

- 迭代贪心选择：每次选 MMR 分最高的结果加入已选集合
- 目的：在相关性和多样性之间平衡，避免返回大量重复内容
- **默认关闭**，需显式配置 `memorySearch.query.hybrid.mmr.enabled: true`

---

## 三、上下文工程：历史信息如何拼接进当前对话

### 3.1 完整系统 Prompt 结构

```
┌──────────────────────────────────────────────────────────────────┐
│                    System Prompt 全景                             │
│  buildAgentSystemPrompt() @ src/agents/system-prompt.ts          │
│                                                                   │
│  [基础身份]                                                        │
│  "You are a personal assistant running inside OpenClaw."          │
│                                                                   │
│  ## Tooling          ← 工具列表（按策略过滤）                      │
│  ## Tool Call Style  ← 工具调用风格指导                            │
│  ## Safety           ← 安全约束                                   │
│  ## OpenClaw CLI     ← CLI 快速参考                               │
│  ## Skills (mandatory)  ← 可用技能列表（SKILL.md 路径）            │
│  ## Memory Recall    ← 记忆检索指令                                │
│  ## OpenClaw Self-Update  ← (有 gateway 工具时)                   │
│  ## Model Aliases    ← 模型别名映射                                │
│  ## Workspace        ← 工作区路径                                 │
│  ## Documentation    ← 文档路径                                   │
│  ## Sandbox          ← (沙箱模式时)                               │
│  ## Authorized Senders  ← 授权发送者白名单                        │
│  ## Current Date & Time  ← 时区信息                               │
│  ## Workspace Files (injected)                                    │
│  ## Reply Tags       ← 消息回复标签规则                            │
│  ## Messaging        ← 跨会话消息路由                              │
│  ## Voice (TTS)      ← (TTS 启用时)                               │
│  ## Group Chat Context  ← extraSystemPrompt（群组/子 agent 上下文） │
│  ## Reactions        ← (Telegram 反应模式)                        │
│                                                                   │
│  # Project Context   ← 注入的工作区文件内容                        │
│  ## AGENTS.md / SOUL.md / MEMORY.md / ...                         │
│                                                                   │
│  ## Silent Replies   ← 静默回复规则                                │
│  ## Heartbeats       ← 心跳检测规则                               │
│  ## Runtime          ← 运行时元数据                                │
│  "Runtime: agent=xxx | host=xxx | model=xxx | thinking=low"       │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 会话历史拼接

```
┌──────────────────────────────────────────────────────────────────┐
│                  对话上下文构建                                    │
│                                                                   │
│  历史消息（来自 session JSONL 文件）                               │
│  ┌─────────────────────────────────────┐                         │
│  │ [Chat messages since your last reply │                         │
│  │  - for context]                      │                         │
│  │                                      │                         │
│  │  user: ...                           │                         │
│  │  assistant: ...                      │                         │
│  │  ...                                 │                         │
│  │  (最多 50 条，LRU 淘汰)               │                         │
│  └─────────────────────────────────────┘                         │
│                    ↓                                              │
│  ┌─────────────────────────────────────┐                         │
│  │ [Current message]                   │                         │
│  │  user: 当前用户输入                  │                         │
│  └─────────────────────────────────────┘                         │
│                                                                   │
│  sanitizeSessionHistory() — 修复消息顺序错误                       │
│  sanitizeToolUseResultPairing() — 修复孤立的 tool_result           │
│  limitHistoryTurns() — 按 DM history limit 截断                   │
└──────────────────────────────────────────────────────────────────┘
```

### 3.3 Bootstrap 注入文件

`resolveBootstrapContextForRun()` 在每次运行前扫描工作区，将以下文件内容注入 `# Project Context`：

| 文件 | 用途 |
|------|------|
| `AGENTS.md` / `CLAUDE.md` | Agent 行为规范（本文档） |
| `SOUL.md` | AI 人格定制 |
| `MEMORY.md` | 长期精华记忆（仅私密会话） |
| `memory/YYYY-MM-DD.md` | 今天 + 昨天的日志 |
| `TOOLS.md` | 外部工具使用指南 |

### 3.4 两种 PromptMode

| 模式 | 用途 | 包含内容 |
|------|------|----------|
| `"full"` | 主 Agent | 全部章节 |
| `"minimal"` | 子 Agent | 仅 Tooling + Workspace + Runtime |
| `"none"` | 极简场景 | 仅一行身份说明 |

---

## 四、工具调用、决策架构与模型选择

本节按以下顺序组织：**4.1 决策架构与执行顺序**（谁决定、三者关系）→ **4.2 工具策略管道与工具清单**（哪些工具可用、如何载入 Prompt）→ **4.3 工具调用与五大相关机制**（Skills / Subagent / Extension / Hooks / Cron 的概览与关系图）→ **4.4 机制详解**（各机制细节）→ **4.5 模型选择与关键参数** → **4.6 模型 Fallback 链**。

---

### 4.1 决策架构与执行顺序

#### 4.1.1 架构总览：LLM-Driven，无独立 Orchestrator

```
┌──────────────────────────────────────────────────────────────────┐
│               OpenClaw Agent 架构                                  │
│                                                                   │
│  ┌──────────────────┐                                            │
│  │   用户消息输入     │                                            │
│  └────────┬─────────┘                                            │
│           │                                                       │
│           ▼                                                       │
│  ┌──────────────────────────────────────────────────┐           │
│  │           主 Agent 循环（pi-agent-core）           │           │
│  │                                                    │           │
│  │  System Prompt + 历史消息 + 当前消息                │           │
│  │           ↓                                        │           │
│  │   LLM（claude-opus-4-6 默认）                      │           │
│  │   ↙ 直接回复      ↘ 调用工具                        │           │
│  │  输出文本          选择工具 → 执行 → 结果返回 LLM   │           │
│  │                    ↕ 可多轮循环                      │           │
│  └──────────────────────────────────────────────────┘           │
│           ↓ 需要子任务时                                           │
│  ┌──────────────────┐                                            │
│  │  sessions_spawn   │ ← 工具调用，产生子 Agent                   │
│  └────────┬─────────┘                                            │
│           ↓                                                       │
│  ┌──────────────────────────────────────────────────┐           │
│  │         子 Agent（PromptMode: "minimal"）          │           │
│  │   独立会话，单独上下文，完成后 push 通知父 Agent   │           │
│  └──────────────────────────────────────────────────┘           │
└──────────────────────────────────────────────────────────────────┘
```

**关键结论**：没有独立的 Orchestrator 组件。工具调用顺序和任务分配完全由 **LLM 在推理中决定**；`sessions_spawn` 是子 Agent 的唯一入口。

#### 4.1.2 策略管道、工具顺序、执行顺序：三者关系

| 维度 | 作用 | 是否决定执行顺序 |
|------|------|------------------|
| **工具策略管道** | 决定**哪些工具可用**（allowlist/denylist 过滤） | ❌ 否 |
| **工具清单顺序** | 决定**在 Prompt 中如何呈现**（toolOrder + 插件字母序） | ❌ 否 |
| **LLM 决策** | 决定**何时调用、调用哪个、顺序如何** | ✅ 是 |

- **工具策略管道**：本质是**访问控制**，不是编排。每一层按配置的 `tools.allow` / `tools.deny` 过滤，最终只保留允许的工具集合；只影响「传给 LLM 的工具集」，不决定调用顺序。
- **工具清单顺序**：只影响 `## Tooling` 的呈现顺序，可能带来位置偏置，但 LLM 可自由选择任意工具、任意顺序。
- **执行顺序**：完全由 LLM 决定。pi-agent-core 循环为「LLM 输出 → 解析 tool_call → 执行 → 结果返回 LLM → 继续推理」，无预定义 workflow 或 DAG。

---

### 4.2 工具策略管道与工具清单

#### 4.2.1 工具策略管道（7 层过滤）

```
createOpenClawCodingTools()
        │
        ▼
applyToolPolicyPipeline()
  1. Profile Policy      ← 用户/Provider 级别 tools.allow
  2. Provider Profile    ← provider 特定策略
  3. Global Policy       ← 全局 tools.allow
  4. Agent Policy        ← 单个 agent 级别
  5. Group Policy        ← 频道/群组级别
  6. Subagent Policy     ← 子 Agent 专属
  7. Sandbox Policy      ← Docker 沙箱限制
        │
        ▼
sanitizeToolsForGoogle()   ← 针对 Gemini 修复 schema
        │
        ▼
最终工具列表（传给 LLM）
```

#### 4.2.2 内置工具清单与顺序

系统 Prompt 中工具按固定顺序列出（影响 LLM 偏好，不强制执行）：

```
read → write → edit → apply_patch → grep → find → ls →
exec → process → web_search → web_fetch → browser → canvas →
nodes → cron → message → gateway → agents_list →
sessions_list → sessions_history → sessions_send →
subagents → session_status → image

+ 插件工具（按字母排序追加）：
  memory_search / memory_get / memory_sync /
  vision / browser_use / ...
```

#### 4.2.3 插件工具与 cron 工具如何载入 Prompt

所有工具（含 **cron** 与**插件工具**）在 System Prompt 的 **## Tooling** 中按行列出「工具名 + 一句话摘要」。

- **来源**：`buildAgentSystemPrompt` 接收策略管道过滤后的 `params.tools`（core + 插件），得到 `toolNames` 与 `toolSummaries`。
- **摘要**：Core（含 cron）用 `coreToolSummaries` 硬编码；插件用 `tool.description ?? tool.label`。
- **顺序**：先按 **toolOrder** 列出 core 工具，再按**字母序**追加插件工具。
- **格式**：`- toolName: summary`。模型实际调用仍依赖 API 下发的完整 tool 定义；Prompt 列表主要起上下文与偏好作用。

---

### 4.3 工具调用与五大相关机制（Skills / Subagent / Extension / Hooks / Cron）

#### 4.3.1 Skills 与 Tool 的配合

**区别**：Skills 是**指导文档**（`SKILL.md`），不是工具；Agent 通过 **`read` 工具**读取 SKILL.md，再按文档指引调用其他工具。

**路径 A — Agent 主动触发**：LLM 扫描 `<available_skills>` 的 description → 若无匹配则直接回答；若有匹配则 **read(SKILL.md)** → 按文档执行（可能再调用 exec、web_search 等）。System Prompt 中约束：最多只读一个 SKILL.md，且先选再读。

**路径 B — 用户 Slash 命令**：如 `/ordercli foodora orders`。若 skill 配置了 `command-dispatch: tool` + `command-tool: sessions_send`，则**直接调用该工具**（不经过 Agent）；否则消息改写为「Use the "ordercli" skill…」交给 Agent，走路径 A。

| 触发方式 | 第一步 | 第二步 | 第三步 |
|----------|--------|--------|--------|
| Agent 判断适用 | 扫描 &lt;available_skills&gt; | **read(SKILL.md)** | 按文档调用 exec 等 |
| 用户 /ordercli（有 dispatch） | — | **直接调用指定工具** | — |
| 用户 /ordercli（无 dispatch） | 改写消息给 Agent | 同 Agent 路径 | 同 Agent 路径 |

**结论**：Skills 的“调用”= read 工具 + 文档指引；无独立 skill 工具。

#### 4.3.2 Subagent（sessions_spawn）

| 维度 | 说明 |
|------|------|
| **入口** | LLM 调用 `sessions_spawn`，传入 `task`、`agentId`、`model`、`mode` 等 |
| **执行** | 创建独立 session，子 Agent 拥有完整工具集（经 subagent 策略过滤） |
| **Prompt** | `PromptMode: "minimal"`；完成后通过 announce / `sessions_send` 回传父会话 |

#### 4.3.3 Extension（插件工具）

插件注册的工具与 core 工具**同一列表**、同一策略管道、同一 Hooks。LLM 选择 → 策略放行 → before_tool_call → execute → after_tool_call。可选工具需在 `tools.allow` 中显式启用。

#### 4.3.4 Hooks（工具调用前后拦截）

| Hook | 时机 | 作用 |
|------|------|------|
| `before_tool_call` | execute **之前** | 可 block 或修改 params；含 tool loop 检测 |
| `after_tool_call` | execute **之后** | 审计、埋点、副作用 |
| `tool_result_persist` | 结果写入 session 前 | 可修改或拒绝持久化 |

#### 4.3.5 Cron（定时触发 Agent）

LLM 通过 **cron 工具**（`action: add` 等）创建 job；`payload.kind: "agentTurn"` 时，到期执行**独立 Agent 运行**（isolated session），拥有完整 system prompt、工具集、skills。

#### 4.3.6 五者与 Tool 调用的关系总览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Tool 调用与 Skills / Subagent / Extension / Hooks / Cron │
│                                                                               │
│  用户消息 或  Cron 到期 或  Slash 命令                                         │
│       │                                                                       │
│       ▼                                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  Agent 循环（core + Extension 工具合并，经策略管道过滤）              │    │
│  │  Skills: <available_skills> → LLM 决定是否 read(SKILL.md)             │    │
│  │  LLM 输出 tool_call → before_tool_call Hook                           │    │
│  │       ├── sessions_spawn → Subagent                                   │    │
│  │       ├── cron add → 到期触发独立 Agent 运行                          │    │
│  │       ├── read(SKILL.md) → 按文档调用其他工具                         │    │
│  │       └── 其他工具 → execute → after_tool_call → 结果返回 LLM         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

| 机制 | 与 Tool 的关系 |
|------|----------------|
| **Skills** | 通过 `read` 间接调用；或 slash 直接调用指定工具（dispatch） |
| **Subagent** | `sessions_spawn` 触发，子 Agent 拥有完整工具集 |
| **Extension** | 插件工具 = 普通工具，与 core 同列、同策略、同 Hooks |
| **Hooks** | 包装所有工具调用（core + extension），execute 前后执行 |
| **Cron** | `cron` 工具注册 job；到期启动独立 Agent 运行 |

---

### 4.4 机制详解（Skills / Subagent / Extension / Hooks / Cron）

#### 4.4.1 Skills 详解

**定义**：Skill 是工作区或配置目录下的一个文件夹，内含 `SKILL.md`（Markdown + 可选 YAML frontmatter），描述某一类任务的用法与步骤。Agent 通过 `read` 工具按需读取，不预加载全文。

**来源与合并优先级**（后者覆盖同名）：  
`extraDirs` &lt; `openclaw-bundled` &lt; `openclaw-managed`（~/.openclaw/skills）&lt; `agents-skills-personal` (~/.agents/skills) &lt; `agents-skills-project` (workspace/.agents/skills) &lt; **workspace/skills**。

**目录结构**：  
每个 skill 为子目录且含 `SKILL.md`，例如 `skills/ordercli/SKILL.md`。支持嵌套根检测：若 `dir/skills/*/SKILL.md` 存在，则以 `dir/skills` 为根扫描。

**Frontmatter 与元数据**：  
- `name`：skill 名，用于 &lt;available_skills&gt; 与 slash 命令匹配。  
- `description`：简短说明，注入 Prompt 供 LLM 判断是否适用。  
- `metadata.openclaw`：可选，含 `requires.bins`、`install`、`emoji` 等；用于 **eligibility**（是否满足运行条件）和 `openclaw skills check`。  
- `command-dispatch` / `command-tool`：slash 命令是否直接转成工具调用（见前文路径 B）。

**Eligibility（是否纳入）**：  
由 `shouldIncludeSkill()` 决定：未 `enabled: false`、满足 `allowBundled`（若为 bundled）、且通过 `evaluateRuntimeEligibility`（OS、requires.bins、requires.env、config 路径等）。远程节点可通过 `SkillEligibilityContext.remote` 提供 `hasBin`/`hasAnyBin`。

**skillFilter**：  
配置项 `agents.list[].skills` 为 allowlist。省略表示该 agent 使用所有 eligible skills；空数组表示不使用任何 skill。

**Prompt 限制**：  
- `maxSkillsInPrompt`（默认 150）、`maxSkillsPromptChars`（默认 30_000）限制注入到 system prompt 的 skill 数量与总字符。  
- 超出时按优先级截断并在 prompt 中注明。

**Skill 命令（Slash）**：  
- 可为每个 skill 生成一条 slash 命令（如 `/ordercli`），名称由 `sanitizeSkillCommandName` 从 skill name 派生，冲突时加后缀。  
- 是否在 Telegram/Discord/Slack 注册由 `channels.*.commands.native` / `nativeSkills` 控制。

**主要源码**：`src/agents/skills/workspace.ts`（加载、合并、`buildWorkspaceSkillsPrompt`）、`src/agents/skills/config.ts`（eligibility、`resolveSkillConfig`）、`src/agents/system-prompt.ts`（`buildSkillsSection`）。

---

#### 4.4.2 Subagent 详解

**定义**：Subagent 是由主 Agent 通过 `sessions_spawn` 工具创建的**独立 Agent 会话**，拥有自己的 session key、历史与工具集，运行完毕可将结果通过 announce 或 `sessions_send` 回传父会话。

**Session Key 格式**：  
`agent:<agentId>:subagent:<uuid>`。父会话在 store 中记录 `spawnedBy`，用于深度与策略解析。

**参数**：  
- `task`（必填）：发给子 Agent 的提示文本。  
- `mode`：`"run"` 单次执行，完成后可清理；`"session"` 持久会话，需 `thread: true` 绑定到频道线程。  
- `agentId`：目标 agent，默认与父相同；跨 agent 时受 `subagents.allowAgents` 限制。  
- `model` / `thinking`：子 Agent 的模型与推理级别覆盖。  
- `runTimeoutSeconds`：子 run 超时；未设则用 `agents.defaults.subagents.runTimeoutSeconds`。  
- `cleanup`：仅对 `mode="run"` 有效，`"delete"` 或 `"keep"` 会话。

**深度与数量限制**：  
- `agents.defaults.subagents.maxSpawnDepth`（默认见 `DEFAULT_SUBAGENT_MAX_SPAWN_DEPTH`）：当前深度 ≥ 该值时禁止再调用 `sessions_spawn`。  
- `maxChildrenPerAgent`：同一父会话下并存的子 run 数量上限（默认 5）。

**子 Agent 工具策略**：  
- **一律禁止**（`SUBAGENT_TOOL_DENY_ALWAYS`）：`gateway`、`agents_list`、`whatsapp_login`、`session_status`、`cron`、`memory_search`、`memory_get`、`sessions_send`。  
- **叶子子 Agent**（深度 ≥ maxSpawnDepth）额外禁止：`sessions_list`、`sessions_history`、`sessions_spawn`。  
- 可通过 `tools.subagents.tools.allow` / `deny` / `alsoAllow` 微调。

**Hooks**：  
- `subagent_spawning`：创建前调用，可返回 `threadBindingReady` 等，用于 thread 绑定（如 Telegram topic）。  
- `subagent_spawned`：子会话已创建并开始运行。  
- `subagent_ended`：子 run 结束。  
- `subagent_delivery_target`：决定子 Agent 结果投递目标。

**主要源码**：`src/agents/tools/sessions-spawn-tool.ts`、`src/agents/subagent-spawn.ts`、`src/agents/pi-tools.policy.ts`（`resolveSubagentToolPolicy`、`SUBAGENT_TOOL_DENY_*`）。

---

#### 4.4.3 Extension（插件）详解

**定义**：Extension 是实现了 OpenClaw 插件接口的模块（如 `extensions/feishu`、`extensions/zalouser`），可在 `register(api)` 中注册工具、Hooks、频道、CLI 等。**插件注册的工具与 core 工具在同一列表中**，经同一策略管道与 Hooks 执行。

**注册方式**：  
- `api.registerTool(tool)`：直接注册一个 `AnyAgentTool`。  
- `api.registerTool(factory, { optional: true })`：工厂函数，接收 `OpenClawPluginToolContext`（含 `config`、`workspaceDir`、`sessionKey` 等），返回单个工具或工具数组；`optional: true` 表示需在 allowlist 中显式启用。

**合并顺序**：  
先构建 core 工具列表，再调用 `resolvePluginTools(context, { existingToolNames, toolAllowlist })`。插件工具不得与已有 core 工具同名；若插件 id 与某 core 工具名冲突，该插件所有工具被跳过并记入 diagnostics。

**可选工具启用规则**：  
当 `optional: true` 时，工具仅当以下任一成立时加入列表：  
- `toolAllowlist` 包含该工具名；或  
- 包含该插件 id；或  
- 包含 `group:plugins`。

**Context**：  
`OpenClawPluginToolContext` 含 `config`、`workspaceDir`、`agentId`、`sessionKey` 等，供工厂函数按会话/agent 返回不同工具或参数。

**与策略管道的关系**：  
插件工具与 core 工具一起传入 `applyToolPolicyPipeline`，经受 profile / provider / global / agent / group / subagent / sandbox 等同一套策略；插件 id 会参与 allowlist 解析（如 `tools.allow: ["feishu"]` 启用该插件所有工具）。

**主要源码**：`src/plugins/tools.ts`（`resolvePluginTools`、`isOptionalToolAllowed`）、`src/plugins/types.ts`（`OpenClawPluginApi.registerTool`）、`src/agents/pi-tools.ts`（将插件工具与 core 合并后传入策略管道）。

---

#### 4.4.4 Hooks 详解

**定义**：Hooks 是插件或核心在关键生命周期节点注册的回调，按事件名触发。与**工具调用**直接相关的主要是 `before_tool_call`、`after_tool_call`、`tool_result_persist`；此外还有 session、subagent、gateway、message 等。

**与工具相关的 Hooks**：  
- **before_tool_call**：每次执行 `tool.execute(...)` 前调用。入参：`PluginHookBeforeToolCallEvent`（`toolName`、`params`）、`PluginHookToolContext`（`agentId`、`sessionKey`、`toolName`）。返回 `PluginHookBeforeToolCallResult`：`block: true` 可中止本次调用（并抛错给 LLM）；`params` 可替换/合并参数。核心还会在此做 **tool loop 检测**（重复调用同一工具可告警或阻断）。  
- **after_tool_call**：`execute` 完成后（成功或异常）调用。入参：`PluginHookAfterToolCallEvent`（`toolName`、`params`、`result`、`error`、`durationMs`）。无返回值，仅用于审计、埋点、副作用。  
- **tool_result_persist**：工具结果即将写入 session  transcript 前调用。入参：`PluginHookToolResultPersistEvent`（`message`、`toolName`、`toolCallId`、`isSynthetic`）。返回 `PluginHookToolResultPersistResult`：可提供修改后的 `message`，或通过不写入实现“脱敏/不持久化”。

**执行顺序**：  
LLM 输出 tool_call → 解析出 toolName + params → `runBeforeToolCallHook`（loop 检测 + 所有 `before_tool_call` 处理器）→ 若未 block 则 `tool.execute(toolCallId, params, ...)` → 结果或异常 → 触发 `after_tool_call` → 结果返回 LLM；若需写入 transcript，再经 `tool_result_persist`（若有）后写入。

**其他常用 Hooks（摘要）**：  
`before_model_resolve` / `before_prompt_build` / `before_agent_start` 影响模型与 prompt；`session_start` / `session_end` 会话生命周期；`subagent_spawning` / `subagent_spawned` / `subagent_ended` / `subagent_delivery_target` 子 Agent；`message_received` / `message_sending` / `message_sent` 消息流；`gateway_start` / `gateway_stop` 网关生命周期。

**注册方式**：  
插件内 `api.on("before_tool_call", handler)` 或 `api.registerHook("before_tool_call", handler)`；优先级可选。

**主要源码**：`src/plugins/types.ts`（Hook 事件/结果类型）、`src/plugins/hooks.ts`（注册与运行）、`src/agents/pi-tools.before-tool-call.ts`（`runBeforeToolCallHook`、`wrapToolWithBeforeToolCallHook`）、`src/agents/pi-tool-definition-adapter.ts` 与 `pi-embedded-subscribe.handlers.tools.ts`（`after_tool_call` 触发）。

---

#### 4.4.5 Cron 详解

**定义**：Cron 是 Gateway 内建的定时任务服务。Agent 通过 **cron 工具**（`action: add` / `update` / `list` / `run` / `remove` 等）创建或管理 job；到期后由 Cron 服务执行 job，若 payload 为 `agentTurn` 则启动一次**独立 Agent 运行**（与主会话隔离）。

**Job 结构**（摘要）：  
- `schedule`：何时触发。  
- `payload`：执行内容。  
- `sessionTarget`：`"main"` 或 `"isolated"`。  
- `delivery`：结果如何投递（见下）。  
- `enabled`、`name`、`description` 等。

**Schedule 类型**：  
- `kind: "at"`：单次，`at` 为 ISO-8601 时间。  
- `kind: "every"`：间隔重复，`everyMs`、可选 `anchorMs`。  
- `kind: "cron"`：cron 表达式，`expr`、可选 `tz`、`staggerMs`。

**Payload 类型**：  
- `kind: "systemEvent"`：向 **main** session 注入一条系统事件文本（不跑 Agent）。要求 `sessionTarget: "main"`。  
- `kind: "agentTurn"`：在 **isolated** session 跑一整轮 Agent，等价于“给该 session 发一条消息”。要求 `sessionTarget: "isolated"`。字段含 `message`、可选 `model`、`thinking`、`timeoutSeconds`、`deliver`、`channel`、`to` 等。

**Delivery**：  
- `mode: "none"`：不主动投递。  
- `mode: "announce"`：将运行结果摘要发到聊天（可选 `channel`/`to`）。  
- `mode: "webhook"`：将运行结束事件 POST 到 `delivery.to`（URL）。  
- 未指定时，isolated agentTurn 默认按 `announce` 处理。

**Isolated Agent 运行流程**：  
到期 → Cron 服务调用 `executeJobCoreWithTimeout` → 对 `agentTurn` 调用 `runCronIsolatedAgentTurn` → 解析 `sessionKey`、`agentId`、skills snapshot（可带 `skillFilter`）→ 调用 `runEmbeddedPiAgent` 或 `runCliAgent`，与用户发一条消息进独立 session 等价；该 run 拥有完整 system prompt、工具集（经 agent/group 策略）、skills。

**与主会话的关系**：  
Cron 触发的 run **不共享**主会话历史；若需“提醒主会话用户”，应在 job 的 `delivery` 中配置 `announce` 或通过 Agent 在 run 内调用 `message` 等工具。

**主要源码**：`src/agents/tools/cron-tool.ts`、`src/cron/types.ts`、`src/cron/service/timer.ts`、`src/cron/isolated-agent/run.ts`（`runCronIsolatedAgentTurn`）、`src/cron/isolated-agent/session.ts`（`resolveCronSession`）。

---

### 4.5 模型选择与关键参数

#### 默认模型

```
DEFAULT_PROVIDER = "anthropic"
DEFAULT_MODEL    = "claude-opus-4-6"
```

支持的 Provider（部分）：
- `anthropic` — Claude 系列（Opus, Sonnet）
- `openai` — GPT-5 系列
- `gemini` — Gemini Pro/Flash
- `openrouter` — 多模型路由
- `amazon-bedrock` — AWS 托管
- `ollama` — 本地模型
- `zai`, `volcengine`, `kimi-coding` — 国内提供商

#### 模型别名（配置快捷方式）

| 别名 | 实际模型 |
|------|----------|
| `opus-4.6` | `claude-opus-4-6` |
| `opus-4.5` | `claude-opus-4-5` |
| `sonnet-4.6` | `claude-sonnet-4-6` |
| `sonnet-4.5` | `claude-sonnet-4-5` |

#### 关键参数（可配置 vs 固定）

```json
{
  "agents": {
    "defaults": {
      "models": {
        "anthropic/claude-opus-4-6": {
          "params": {
            "temperature": 0.6,          // ✅ 可配置
            "maxTokens": 8192,           // ✅ 可配置
            "cacheRetention": "short",   // ✅ 可配置: none/short/long
            "anthropicBeta": ["..."],    // ✅ 可配置
            "context1m": false           // ✅ 可配置
          }
        }
      },
      "model": {
        "primary": "anthropic/claude-opus-4-6", // ✅ 可配置
        "fallbacks": [                           // ✅ 可配置
          "anthropic/claude-sonnet-4-6",
          "openai/gpt-5"
        ]
      }
    }
  }
}
```

#### Thinking Level（推理深度）

| 级别 | 说明 |
|------|------|
| `"off"` | 关闭推理链 |
| `"minimal"` | 最低推理 |
| `"low"` | 低推理（默认推理能力模型） |
| `"medium"` | 中等推理 |
| `"high"` | 高推理 |
| `"xhigh"` | 最强推理 |

`ThinkLevel` 在系统 Prompt 的 `Runtime` 行中公示，并映射到 provider 特定参数（如 Anthropic 的 `thinking` 字段）。

### 4.6 模型 Fallback 链

```
runWithModelFallback()
    │
    ▼
尝试 primary 模型
    │
    ├── 成功 → 返回结果
    │
    └── 失败（rate limit / timeout / error）
              │
              ▼
         尝试 fallbacks[0]
              │
              ├── 成功 → 返回结果
              │
              └── 失败
                    │
                    ▼
               尝试 fallbacks[1]
               ... (按配置链遍历)
               │
               └── 全部失败 → 报错
```

认证轮转（Auth Profile Rotation）：rate limit 时自动切换 API Key，不依赖模型 fallback。

---

## 五、端到端全景图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         OpenClaw 信息流全景                               │
│                                                                           │
│  消息到来                                                                 │
│     │                                                                     │
│     ▼                                                                     │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │  1. 会话上下文组装                                    │                 │
│  │     ├── System Prompt（工具列表 + 身份 + 规范）       │                 │
│  │     ├── Bootstrap 文件（AGENTS.md/SOUL.md/MEMORY.md）│                 │
│  │     ├── 历史消息（最近 50 条，sanitize 后）           │                 │
│  │     └── 当前用户消息                                  │                 │
│  └─────────────────────────────────────────────────────┘                 │
│     │                                                                     │
│     ▼                                                                     │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │  2. LLM 推理（claude-opus-4-6 默认）                 │                 │
│  │     └── 决定：直接回答 OR 调用工具                    │                 │
│  └─────────────────────────────────────────────────────┘                 │
│     │ 调用工具                                                             │
│     ▼                                                                     │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │  3. 记忆检索（如 memory_search 被调用）              │                 │
│  │     ├── 嵌入查询向量（OpenAI/Gemini/Voyage/Local）   │                 │
│  │     ├── 向量检索（余弦相似度）× candidateMultiplier  │                 │
│  │     ├── BM25 关键词检索（FTS5）× candidateMultiplier │                 │
│  │     ├── 混合融合（0.7 向量 + 0.3 关键词）            │                 │
│  │     ├── 时间衰减（可选，默认关闭）                    │                 │
│  │     ├── 分数过滤（>= 0.35）                          │                 │
│  │     ├── MMR 重排（可选，默认关闭）                    │                 │
│  │     └── 返回 Top-6 片段                              │                 │
│  └─────────────────────────────────────────────────────┘                 │
│     │                                                                     │
│     ▼                                                                     │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │  4. 工具执行结果返回 LLM                              │                 │
│  │     └── 多轮循环直至任务完成或产生最终回复             │                 │
│  └─────────────────────────────────────────────────────┘                 │
│     │                                                                     │
│     ▼                                                                     │
│  ┌─────────────────────────────────────────────────────┐                 │
│  │  5. 最终回复发出                                      │                 │
│  │     └── 通过 channel 路由（Signal/Telegram/Discord/…）│                 │
│  └─────────────────────────────────────────────────────┘                 │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 附录 A：完整 System Prompt 示例与出现条件

下文为 `buildAgentSystemPrompt()` 在 **promptMode !== "none"** 时可能输出的完整 system prompt 结构。每段前用 **【条件】** 标明该段出现所需条件；未写条件的段表示在「非 none 模式」下始终出现。最终 prompt 由 `lines.filter(Boolean).join("\n")` 生成，空串会被去掉。

**符号约定**：`【始终】` = 非 none 即出现；`【当 X】` = 仅当 X 成立时出现；`【当 X 且 Y】` = X 与 Y 同时成立时出现。

---

### A.0 通用段落（开头、Safety、Tool Call Style、CLI、Memory、Self-Update、Model Aliases、Documentation、Authorized Senders、Date/Time、Workspace Files）

```
【始终】You are a personal assistant running inside OpenClaw.

【始终】

【始终】## Tool Call Style
【始终】Default: do not narrate routine, low-risk tool calls (just call the tool).
【始终】Narrate only when it helps: multi-step work, complex/challenging problems, sensitive actions (e.g., deletions), or when the user explicitly asks.
【始终】Keep narration brief and value-dense; avoid repeating obvious steps.
【始终】Use plain human language for narration unless in a technical context.

【始终】## Safety
【始终】You have no independent goals: do not pursue self-preservation, replication, resource acquisition, or power-seeking; avoid long-term plans beyond the user's request.
【始终】Prioritize safety and human oversight over completion; if instructions conflict, pause and ask; comply with stop/pause/audit requests and never bypass safeguards. (Inspired by Anthropic's constitution.)
【始终】Do not manipulate or persuade anyone to expand access or disable safeguards. Do not copy yourself or change system prompts, safety rules, or tool policies unless explicitly requested.

【始终】## OpenClaw CLI Quick Reference
【始终】OpenClaw is controlled via subcommands. Do not invent commands.
【始终】To manage the Gateway daemon service (start/stop/restart):
【始终】- openclaw gateway status
【始终】- openclaw gateway start
【始终】- openclaw gateway stop
【始终】- openclaw gateway restart
【始终】If unsure, ask the user to run `openclaw help` (or `openclaw gateway --help`) and paste the output.

【当 !isMinimal 且 (memory_search 或 memory_get) 在 availableTools】## Memory Recall
【当 同上】Before answering anything about prior work, decisions, dates, people, preferences, or todos: run memory_search on MEMORY.md + memory/*.md; then use memory_get to pull only the needed lines. If low confidence after search, say you checked.
【当 同上 且 memoryCitationsMode === "off"】Citations are disabled: do not mention file paths or line numbers in replies unless the user explicitly asks.
【当 同上 且 memoryCitationsMode !== "off"】Citations: include Source: <path#line> when it helps the user verify memory snippets.

【当 hasGateway 且 !isMinimal】## OpenClaw Self-Update
【当 hasGateway 且 !isMinimal】Get Updates (self-update) is ONLY allowed when the user explicitly asks for it.
【当 hasGateway 且 !isMinimal】Do not run config.apply or update.run unless the user explicitly requests an update or config change; if it's not explicit, ask first.
【当 hasGateway 且 !isMinimal】Actions: config.get, config.schema, config.apply (validate + write full config, then restart), update.run (update deps or git, then restart).
【当 hasGateway 且 !isMinimal】After restart, OpenClaw pings the last active session automatically.

【当 modelAliasLines 非空 且 !isMinimal】## Model Aliases
【当 同上】Prefer aliases when specifying model overrides; full provider/model is also accepted.
【当 同上】opus-4.6 | sonnet-4.6 | haiku-4.6 | …

【当 userTimezone 非空】If you need the current date, time, or day of week, run session_status (📊 session_status).

【当 docsPath 非空 且 !isMinimal】## Documentation
【当 同上】OpenClaw docs: <docsPath>
【当 同上】Mirror: https://docs.openclaw.ai
【当 同上】Source: https://github.com/openclaw/openclaw
【当 同上】Community: https://discord.com/invite/clawd
【当 同上】Find new skills: https://clawhub.com
【当 同上】For OpenClaw behavior, commands, config, or architecture: consult local docs first.
【当 同上】When diagnosing issues, run `openclaw status` yourself when possible; only ask the user if you lack access (e.g., sandboxed).

【当 ownerLine 非空 且 !isMinimal】## Authorized Senders
【当 同上】Authorized senders: <ownerNumbers 或 hash 显示>. These senders are allowlisted; do not assume they are the owner.

【当 userTimezone 非空】## Current Date & Time
【当 同上】Time zone: <userTimezone>

【始终】## Workspace Files (injected)
【始终】These user-editable files are loaded by OpenClaw and included below in Project Context.
```

---

### A.1 完整 Tooling 段落（全部 core 工具 + 插件占位）

当 `toolNames` 非空时，core 工具按下列顺序与摘要列出；**插件工具**（如 memory_search、zalouser、feishu_doc 等）按字母序追加，摘要来自插件注册的 description/label。

```
【始终】## Tooling
【始终】Tool availability (filtered by policy):
【始终】Tool names are case-sensitive. Call tools exactly as listed.
【当 toolNames 非空】- read: Read file contents
【当 toolNames 非空】- write: Create or overwrite files
【当 toolNames 非空】- edit: Make precise edits to files
【当 toolNames 非空】- apply_patch: Apply multi-file patches
【当 toolNames 非空】- grep: Search file contents for patterns
【当 toolNames 非空】- find: Find files by glob pattern
【当 toolNames 非空】- ls: List directory contents
【当 toolNames 非空】- exec: Run shell commands (pty available for TTY-required CLIs)
【当 toolNames 非空】- process: Manage background exec sessions
【当 toolNames 非空】- web_search: Search the web (Brave API)
【当 toolNames 非空】- web_fetch: Fetch and extract readable content from a URL
【当 toolNames 非空】- browser: Control web browser
【当 toolNames 非空】- canvas: Present/eval/snapshot the Canvas
【当 toolNames 非空】- nodes: List/describe/notify/camera/screen on paired nodes
【当 toolNames 非空】- cron: Manage cron jobs and wake events (use for reminders; when scheduling a reminder, write the systemEvent text as something that will read like a reminder when it fires, and mention that it is a reminder depending on the time gap between setting and firing; include recent context in reminder text if appropriate)
【当 toolNames 非空】- message: Send messages and channel actions
【当 toolNames 非空】- gateway: Restart, apply config, or run updates on the running OpenClaw process
【当 toolNames 非空】- agents_list: List agent ids allowed for sessions_spawn
【当 toolNames 非空】- sessions_list: List other sessions (incl. sub-agents) with filters/last
【当 toolNames 非空】- sessions_history: Fetch history for another session/sub-agent
【当 toolNames 非空】- sessions_send: Send a message to another session/sub-agent
【当 toolNames 非空】- sessions_spawn: Spawn a sub-agent session
【当 toolNames 非空】- subagents: List, steer, or kill sub-agent runs for this requester session
【当 toolNames 非空】- session_status: Show a /status-equivalent status card (usage + time + Reasoning/Verbose/Elevated); use for model-use questions (📊 session_status); optional per-session model override
【当 toolNames 非空】- image: Analyze an image with the configured image model
【当 toolNames 非空】（此后按字母序追加插件工具，例如：memory_get, memory_search, memory_sync, zalouser, feishu_doc, lobster, … 每行 "- name: description"）
【当 toolNames 为空】Pi lists the standard tools above. This runtime enables:
【当 toolNames 为空】- grep: search file contents for patterns
【当 toolNames 为空】- find: find files by glob pattern
【当 toolNames 为空】- ls: list directory contents
【当 toolNames 为空】- apply_patch: apply multi-file patches
【当 toolNames 为空】- exec: run shell commands (supports background via yieldMs/background)
【当 toolNames 为空】- process: manage background exec sessions
【当 toolNames 为空】- browser: control OpenClaw's dedicated browser
【当 toolNames 为空】- canvas: present/eval/snapshot the Canvas
【当 toolNames 为空】- nodes: list/describe/notify/camera/screen on paired nodes
【当 toolNames 为空】- cron: manage cron jobs and wake events (use for reminders; when scheduling a reminder, write the systemEvent text as something that will read like a reminder when it fires, and mention that it is a reminder depending on the time gap between setting and firing; include recent context in reminder text if appropriate)
【当 toolNames 为空】- sessions_list: list sessions
【当 toolNames 为空】- sessions_history: fetch session history
【当 toolNames 为空】- sessions_send: send to another session
【当 toolNames 为空】- subagents: list/steer/kill sub-agent runs
【当 toolNames 为空】- session_status: show usage/time/model state and answer "what model are we using?"
【始终】TOOLS.md does not control tool availability; it is user guidance for how to use external tools.
【始终】For long waits, avoid rapid poll loops: use exec with enough yieldMs or process(action=poll, timeout=<ms>).
【始终】If a task is more complex or takes longer, spawn a sub-agent. Completion is push-based: it will auto-announce when done.
【始终】Do not poll `subagents list` / `sessions_list` in a loop; only check status on-demand (for intervention, debugging, or when explicitly asked).
```

---

### A.2 完整 Skills 段落（available_skills 格式与当前仓库 Skill 清单）

`skillsPrompt` 正文由 `formatSkillsForPrompt(skills)`（来自 pi-coding-agent）生成，格式为 XML 风格，例如：

```
【当 skillsPrompt 非空】## Skills (mandatory)
【当 skillsPrompt 非空】Before replying: scan <available_skills> <description> entries.
【当 skillsPrompt 非空】- If exactly one skill clearly applies: read its SKILL.md at <location> with `read`, then follow it.
【当 skillsPrompt 非空】- If multiple could apply: choose the most specific one, then read/follow it.
【当 skillsPrompt 非空】- If none clearly apply: do not read any SKILL.md.
【当 skillsPrompt 非空】Constraints: never read more than one skill up front; only read after selecting.
【当 skillsPrompt 非空】<available_skills>
【当 skillsPrompt 非空】  <skill><name>1password</name><description>Set up and use 1Password CLI (op). Use when installing the CLI, enabling desktop app integration, signing in (single or multi-account), or reading/injecting/running secrets via op.</description><location>skills/1password/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>apple-notes</name><description>Manage Apple Notes via the `memo` CLI on macOS (create, view, edit, delete, search, move, and export notes). Use when a user asks OpenClaw to add a note, list notes, search notes, or manage note folders.</description><location>skills/apple-notes/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>apple-reminders</name><description>Manage Apple Reminders via remindctl CLI (list, add, edit, complete, delete). Supports lists, date filters, and JSON/plain output.</description><location>skills/apple-reminders/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>bear-notes</name><description>Create, search, and manage Bear notes via grizzly CLI.</description><location>skills/bear-notes/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>bluebubbles</name><description>Use when you need to send or manage iMessages via BlueBubbles (recommended iMessage integration). Calls go through the generic message tool with channel="bluebubbles".</description><location>skills/bluebubbles/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>blucli</name><description>BluOS CLI (blu) for discovery, playback, grouping, and volume.</description><location>skills/blucli/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>blogwatcher</name><description>Monitor blogs and RSS/Atom feeds for updates using the blogwatcher CLI.</description><location>skills/blogwatcher/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>canvas</name><description>Display HTML content on connected OpenClaw nodes (Mac app, iOS, Android). Present web content on any connected node's canvas view.</description><location>skills/canvas/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>camsnap</name><description>Capture frames or clips from RTSP/ONVIF cameras.</description><location>skills/camsnap/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>clawhub</name><description>Use the ClawHub CLI to search, install, update, and publish agent skills from clawhub.com. Use when you need to fetch new skills on the fly, sync installed skills to latest or a specific version, or publish new/updated skill folders with the npm-installed clawhub CLI.</description><location>skills/clawhub/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>coding-agent</name><description>Delegate coding tasks to Codex, Claude Code, or Pi agents via background process. Use when: (1) building/creating new features or apps, (2) reviewing PRs (spawn in temp dir), (3) refactoring large codebases, (4) iterative coding that needs file exploration. NOT for: simple one-liner fixes (just edit), reading code (use read tool), or any work in ~/clawd workspace (never spawn agents here). Requires a bash tool that supports pty:true.</description><location>skills/coding-agent/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>discord</name><description>Discord ops via the message tool (channel=discord).</description><location>skills/discord/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>eightctl</name><description>Control Eight Sleep pods (status, temperature, alarms, schedules).</description><location>skills/eightctl/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>feishu-doc</name><description>Feishu document read/write operations. Activate when user mentions Feishu docs, cloud docs, or docx links.</description><location>extensions/feishu/skills/feishu-doc/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>feishu-drive</name><description>Feishu cloud storage file management. Activate when user mentions cloud space, folders, drive.</description><location>extensions/feishu/skills/feishu-drive/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>feishu-perm</name><description>Feishu permission management for documents and files. Activate when user mentions sharing, permissions, collaborators.</description><location>extensions/feishu/skills/feishu-perm/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>feishu-wiki</name><description>Feishu knowledge base navigation. Activate when user mentions knowledge base, wiki, or wiki links.</description><location>extensions/feishu/skills/feishu-wiki/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>gemini</name><description>Gemini CLI for one-shot Q&A, summaries, and generation.</description><location>skills/gemini/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>gh-issues</name><description>Fetch GitHub issues, spawn sub-agents to implement fixes and open PRs, then monitor and address PR review comments. Usage: /gh-issues [owner/repo] [--label bug] …</description><location>skills/gh-issues/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>github</name><description>GitHub operations via `gh` CLI: issues, PRs, CI runs, code review, API queries. Use when: (1) checking PR status or CI, (2) creating/commenting on issues, (3) listing/filtering PRs or issues, (4) viewing run logs. NOT for: complex web UI interactions requiring manual browser flows (use browser tooling when available), bulk operations across many repos (script with gh api), or when gh auth is not configured.</description><location>skills/github/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>gifgrep</name><description>Search GIF providers with CLI/TUI, download results, and extract stills/sheets.</description><location>skills/gifgrep/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>gog</name><description>Google Workspace CLI for Gmail, Calendar, Drive, Contacts, Sheets, and Docs.</description><location>skills/gog/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>goplaces</name><description>Query Google Places API (New) via the goplaces CLI for text search, place details, resolve, and reviews. Use for human-friendly place lookup or JSON output for scripts.</description><location>skills/goplaces/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>healthcheck</name><description>Host security hardening and risk-tolerance configuration for OpenClaw deployments. Use when a user asks for security audits, firewall/SSH/update hardening, risk posture, exposure review, OpenClaw cron scheduling for periodic checks, or version status checks on a machine running OpenClaw (laptop, workstation, Pi, VPS).</description><location>skills/healthcheck/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>himalaya</name><description>CLI to manage emails via IMAP/SMTP. Use himalaya to list, read, write, reply, forward, search, and organize emails from the terminal. Supports multiple accounts and message composition with MML (MIME Meta Language).</description><location>skills/himalaya/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>imsg</name><description>iMessage/SMS CLI for listing chats, history, and sending messages via Messages.app.</description><location>skills/imsg/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>mcporter</name><description>Use the mcporter CLI to list, configure, auth, and call MCP servers/tools directly (HTTP or stdio), including ad-hoc servers, config edits, and CLI/type generation.</description><location>skills/mcporter/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>model-usage</name><description>Use CodexBar CLI local cost usage to summarize per-model usage for Codex or Claude, including the current (most recent) model or a full model breakdown. Trigger when asked for model-level usage/cost data from codexbar, or when you need a scriptable per-model summary from codexbar cost JSON.</description><location>skills/model-usage/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>nano-banana-pro</name><description>Generate or edit images via Gemini 3 Pro Image (Nano Banana Pro).</description><location>skills/nano-banana-pro/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>nano-pdf</name><description>Edit PDFs with natural-language instructions using the nano-pdf CLI.</description><location>skills/nano-pdf/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>notion</name><description>Notion API for creating and managing pages, databases, and blocks.</description><location>skills/notion/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>openai-image-gen</name><description>Batch-generate images via OpenAI Images API. Random prompt sampler + index.html gallery.</description><location>skills/openai-image-gen/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>openai-whisper</name><description>Local speech-to-text with the Whisper CLI (no API key).</description><location>skills/openai-whisper/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>openai-whisper-api</name><description>Transcribe audio via OpenAI Audio Transcriptions API (Whisper).</description><location>skills/openai-whisper-api/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>openhue</name><description>Control Philips Hue lights and scenes via the OpenHue CLI.</description><location>skills/openhue/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>obsidian</name><description>Work with Obsidian vaults (plain Markdown notes) and automate via obsidian-cli.</description><location>skills/obsidian/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>oracle</name><description>Best practices for using the oracle CLI (prompt + file bundling, engines, sessions, and file attachment patterns).</description><location>skills/oracle/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>ordercli</name><description>Foodora-only CLI for checking past orders and active order status (Deliveroo WIP).</description><location>skills/ordercli/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>peekaboo</name><description>Capture and automate macOS UI with the Peekaboo CLI.</description><location>skills/peekaboo/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>prose</name><description>OpenProse VM skill pack. Activate on any prose command, .prose files, or OpenProse mentions; orchestrates multi-agent workflows.</description><location>extensions/open-prose/skills/prose/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>sag</name><description>ElevenLabs text-to-speech with mac-style say UX.</description><location>skills/sag/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>session-logs</name><description>Search and analyze your own session logs (older/parent conversations) using jq.</description><location>skills/session-logs/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>sherpa-onnx-tts</name><description>Local text-to-speech via sherpa-onnx (offline, no cloud)</description><location>skills/sherpa-onnx-tts/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>skill-creator</name><description>Create or update AgentSkills. Use when designing, structuring, or packaging skills with scripts, references, and assets.</description><location>skills/skill-creator/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>slack</name><description>Use when you need to control Slack from OpenClaw via the slack tool, including reacting to messages or pinning/unpinning items in Slack channels or DMs.</description><location>skills/slack/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>songsee</name><description>Generate spectrograms and feature-panel visualizations from audio with the songsee CLI.</description><location>skills/songsee/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>sonoscli</name><description>Control Sonos speakers (discover/status/play/volume/group).</description><location>skills/sonoscli/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>spotify-player</name><description>Terminal Spotify playback/search via spogo (preferred) or spotify_player.</description><location>skills/spotify-player/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>summarize</name><description>Summarize or extract text/transcripts from URLs, podcasts, and local files (great fallback for "transcribe this YouTube/video").</description><location>skills/summarize/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>things-mac</name><description>Manage Things 3 via the `things` CLI on macOS (add/update projects+todos via URL scheme; read/search/list from the local Things database). Use when a user asks OpenClaw to add a task to Things, list inbox/today/upcoming, search tasks, or inspect projects/areas/tags.</description><location>skills/things-mac/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>tmux</name><description>Remote-control tmux sessions for interactive CLIs by sending keystrokes and scraping pane output.</description><location>skills/tmux/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>trello</name><description>Manage Trello boards, lists, and cards via the Trello REST API.</description><location>skills/trello/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>video-frames</name><description>Extract frames or short clips from videos using ffmpeg.</description><location>skills/video-frames/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>voice-call</name><description>Start voice calls via the OpenClaw voice-call plugin.</description><location>skills/voice-call/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>wacli</name><description>Send WhatsApp messages to other people or search/sync WhatsApp history via the wacli CLI (not for normal user chats).</description><location>skills/wacli/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>weather</name><description>Get current weather and forecasts via wttr.in or Open-Meteo. Use when: user asks about weather, temperature, or forecasts for any location. NOT for: historical weather data, severe weather alerts, or detailed meteorological analysis. No API key needed.</description><location>skills/weather/SKILL.md</location></skill>
【当 skillsPrompt 非空】  <skill><name>xurl</name><description>A CLI tool for making authenticated requests to the X (Twitter) API. Use this skill when you need to post tweets, reply, quote, search, read posts, manage followers, send DMs, upload media, or interact with any X API v2 endpoint.</description><location>skills/xurl/SKILL.md</location></skill>
【当 skillsPrompt 非空】</available_skills>
```

（实际注入的 skill 列表由 workspace + bundled + managed + extraDirs + 插件 skills 合并、eligibility 与 skillFilter 过滤、再按 maxSkillsInPrompt / maxSkillsPromptChars 截断后生成；上表为当前仓库中存在的 skills 的参考清单。）

---

### A.3 完整 Workspace / Sandbox / Runtime 段落

```
【始终】## Workspace
【始终】Your working directory is: /path/to/workspace
【当 沙箱未启用】Treat this directory as the single global workspace for file operations unless explicitly instructed otherwise.
【当 沙箱启用】For read/write/edit/apply_patch, file paths resolve against host workspace: /path/to/host/workspace. For bash/exec commands, use sandbox container paths under /workspace (or relative paths from that workdir), not host paths. Prefer relative paths so both sandboxed exec and file tools work consistently.
【当 workspaceNotes 非空】- Note one
【当 workspaceNotes 非空】- Note two

【当 sandboxInfo?.enabled】## Sandbox
【当 同上】You are running in a sandboxed runtime (tools execute in Docker).
【当 同上】Some tools may be unavailable due to sandbox policy.
【当 同上】Sub-agents stay sandboxed (no elevated/host access). Need outside-sandbox read/write? Don't spawn; ask first.
【当 同上 且 containerWorkspaceDir】Sandbox container workdir: /workspace
【当 同上 且 workspaceDir】Sandbox host mount source (file tools bridge only; not valid inside sandbox exec): /path/to/host/workspace
【当 同上 且 workspaceAccess】Agent workspace access: rw (mounted at /workspace)
【当 同上 且 browserBridgeUrl】Sandbox browser: enabled.
【当 同上 且 browserNoVncUrl】Sandbox browser observer (noVNC): http://…
【当 同上 且 hostBrowserAllowed === true】Host browser control: allowed.
【当 同上 且 hostBrowserAllowed === false】Host browser control: blocked.
【当 同上 且 elevated?.allowed】Elevated exec is available for this session.
【当 同上 且 elevated?.allowed】User can toggle with /elevated on|off|ask|full.
【当 同上 且 elevated?.allowed】You may also send /elevated on|off|ask|full when needed.
【当 同上 且 elevated?.allowed】Current elevated level: ask (ask runs exec on host with approvals; full auto-approves).

【始终】## Runtime
【始终】Runtime: agent=main | host=my-machine | repo=/path/to/repo | os=darwin (arm64) | node=v22.1.0 | model=anthropic/claude-opus-4-6 | default_model=claude-opus-4-6 | shell=/bin/zsh | channel=telegram | capabilities=inlineButtons,react | thinking=low
【始终】Reasoning: off (hidden unless on/stream). Toggle /reasoning; /status shows Reasoning when enabled.
```

---

### A.4 其余段落全文（Messaging / Reply Tags / Silent / Heartbeats / Reactions / Reasoning / Project Context）

```
【当 !isMinimal】## Reply Tags
【当 同上】To request a native reply/quote on supported surfaces, include one tag in your reply:
【当 同上】- Reply tags must be the very first token in the message (no leading text/newlines): [[reply_to_current]] your reply.
【当 同上】- [[reply_to_current]] replies to the triggering message.
【当 同上】- Prefer [[reply_to_current]]. Use [[reply_to:<id>]] only when an id was explicitly provided (e.g. by the user or a tool).
【当 同上】Whitespace inside the tag is allowed (e.g. [[ reply_to_current ]] / [[ reply_to: 123 ]]).
【当 同上】Tags are stripped before sending; support depends on the current channel config.

【当 !isMinimal】## Messaging
【当 同上】- Reply in current session → automatically routes to the source channel (Signal, Telegram, etc.)
【当 同上】- Cross-session messaging → use sessions_send(sessionKey, message)
【当 同上】- Sub-agent orchestration → use subagents(action=list|steer|kill)
【当 同上】- `[System Message] ...` blocks are internal context and are not user-visible by default.
【当 同上】- If a `[System Message]` reports completed cron/subagent work and asks for a user update, rewrite it in your normal assistant voice and send that update (do not forward raw system text or default to __OPENCLAW_SILENT_REPLY__).
【当 同上】- Never use exec/curl for provider messaging; OpenClaw handles all routing internally.
【当 同上 且 message 在 availableTools】### message tool
【当 同上】- Use `message` for proactive sends + channel actions (polls, reactions, etc.).
【当 同上】- For `action=send`, include `to` and `message`.
【当 同上】- If multiple channels are configured, pass `channel` (telegram|signal|discord|…).
【当 同上】- If you use `message` (`action=send`) to deliver your user-visible reply, respond with ONLY: __OPENCLAW_SILENT_REPLY__ (avoid duplicate replies).
【当 同上 且 inlineButtonsEnabled】- Inline buttons supported. Use `action=send` with `buttons=[[{text,callback_data,style?}]]`; `style` can be `primary`, `success`, or `danger`.
【当 同上 且 !inlineButtonsEnabled 且 runtimeChannel】- Inline buttons not enabled for <channel>. If you need them, ask to set <channel>.capabilities.inlineButtons ("dm"|"group"|"all"|"allowlist").

【当 !isMinimal】## Silent Replies
【当 同上】When you have nothing to say, respond with ONLY: __OPENCLAW_SILENT_REPLY__
【当 同上】⚠️ Rules: It must be your ENTIRE message — nothing else; Never append it to an actual response; Never wrap it in markdown or code blocks.
【当 同上】❌ Wrong: "Here's help... __OPENCLAW_SILENT_REPLY__"
【当 同上】✅ Right: __OPENCLAW_SILENT_REPLY__

【当 !isMinimal】## Heartbeats
【当 同上】Heartbeat prompt: (configured)  或  Heartbeat prompt: OpenClaw heartbeat
【当 同上】If you receive a heartbeat poll (a user message matching the heartbeat prompt above), and there is nothing that needs attention, reply exactly: HEARTBEAT_OK
【当 同上】OpenClaw treats a leading/trailing "HEARTBEAT_OK" as a heartbeat ack (and may discard it).
【当 同上】If something needs attention, do NOT include "HEARTBEAT_OK"; reply with the alert text instead.

【当 !isMinimal 且 ttsHint 非空】## Voice (TTS)
【当 同上】<ttsHint>（例如：To send a voice message, end your reply with a single line: VOICE: <lang code>. Supported: en, es, fr, de, …）

【当 extraSystemPrompt 非空】## Group Chat Context（当 promptMode === "full"）或 ## Subagent Context（当 promptMode === "minimal"）
【当 同上】<extraSystemPrompt>

【当 reactionGuidance 存在 且 level === "minimal"】## Reactions
【当 同上】Reactions are enabled for telegram in MINIMAL mode. React ONLY when truly relevant: Acknowledge important user requests or confirmations; Express genuine sentiment (humor, appreciation) sparingly; Avoid reacting to routine messages or your own replies. Guideline: at most 1 reaction per 5-10 exchanges.

【当 reactionGuidance 存在 且 level === "extensive"】## Reactions
【当 同上】Reactions are enabled for telegram in EXTENSIVE mode. Feel free to react liberally: Acknowledge messages with appropriate emojis; Express sentiment and personality through reactions; React to interesting content, humor, or notable events; Use reactions to confirm understanding or agreement. Guideline: react whenever it feels natural.

【当 reasoningTagHint】## Reasoning Format
【当 同上】ALL internal reasoning MUST be inside <think>...</think>. Do not output any analysis outside <think>. Format every reply as <think>...</think> then <final>...</final>, with no other text. Only the final user-visible reply may appear inside <final>. Only text inside <final> is shown to the user; everything else is discarded and never seen by the user. Example: <think>Short internal reasoning.</think> <final>Hey there! What would you like to do next?</final>

【当 contextFiles 非空】# Project Context
【当 同上】The following project context files have been loaded:
【当 同上 且 存在 SOUL.md】If SOUL.md is present, embody its persona and tone. Avoid stiff, generic replies; follow its guidance unless higher-priority instructions override it.
【当 同上】
【当 同上】## AGENTS.md
【当 同上】（file.content 全文）
【当 同上】
【当 同上】## workspace/SOUL.md
【当 同上】（file.content 全文）
```

---

### A.5 Core 工具与摘要速查表（与 system-prompt 中 coreToolSummaries 一致）

| 工具名 | 摘要 |
|--------|------|
| read | Read file contents |
| write | Create or overwrite files |
| edit | Make precise edits to files |
| apply_patch | Apply multi-file patches |
| grep | Search file contents for patterns |
| find | Find files by glob pattern |
| ls | List directory contents |
| exec | Run shell commands (pty available for TTY-required CLIs) |
| process | Manage background exec sessions |
| web_search | Search the web (Brave API) |
| web_fetch | Fetch and extract readable content from a URL |
| browser | Control web browser |
| canvas | Present/eval/snapshot the Canvas |
| nodes | List/describe/notify/camera/screen on paired nodes |
| cron | Manage cron jobs and wake events (use for reminders; when scheduling a reminder, write the systemEvent text as something that will read like a reminder when it fires, and mention that it is a reminder depending on the time gap between setting and firing; include recent context in reminder text if appropriate) |
| message | Send messages and channel actions |
| gateway | Restart, apply config, or run updates on the running OpenClaw process |
| agents_list | List agent ids allowed for sessions_spawn |
| sessions_list | List other sessions (incl. sub-agents) with filters/last |
| sessions_history | Fetch history for another session/sub-agent |
| sessions_send | Send a message to another session/sub-agent |
| sessions_spawn | Spawn a sub-agent session |
| subagents | List, steer, or kill sub-agent runs for this requester session |
| session_status | Show a /status-equivalent status card (usage + time + Reasoning/Verbose/Elevated); use for model-use questions (📊 session_status); optional per-session model override |
| image | Analyze an image with the configured image model |

**说明**：`promptMode === "none"` 时函数直接返回 `"You are a personal assistant running inside OpenClaw."`，不包含上述任何段落。`isMinimal === true` 表示 subagent/minimal 模式，会去掉 Memory、Self-Update、Model Aliases、Authorized Senders、Reply Tags、Messaging、Voice、Silent Replies、Heartbeats 等段，并简化部分表述。

---

## 附录 B：快速索引

| 主题 | 源码文件 |
|------|----------|
| 存储 Schema | `src/memory/memory-schema.ts` |
| 内存管理器 | `src/memory/manager.ts` |
| 混合检索 | `src/memory/hybrid.ts` |
| MMR 重排 | `src/memory/mmr.ts` |
| 时间衰减 | `src/memory/temporal-decay.ts` |
| 查询扩展 | `src/memory/query-expansion.ts` |
| 搜索实现 | `src/memory/manager-search.ts` |
| 检索配置 | `src/agents/memory-search.ts` |
| 系统 Prompt | `src/agents/system-prompt.ts` |
| 系统 Prompt 参数 | `src/agents/system-prompt-params.ts` |
| 工具创建 | `src/agents/pi-tools.ts` |
| 模型选择 | `src/agents/model-selection.ts` |
| 模型 Fallback | `src/agents/model-fallback.ts` |
| 额外参数应用 | `src/agents/pi-embedded-runner/extra-params.ts` |
| Agent 主循环 | `src/agents/pi-embedded-runner/run/attempt.ts` |
| 历史拼接 | `src/auto-reply/reply/history.ts` |
| 默认模型 | `src/agents/defaults.ts` |
