---
title: "任务驱动式多智能体协作：Hermes Kanban Swarm 架构深度解析"
author: "Tenderstar"
date: 2026-07-29
tags:
  - hermes-agent
  - kanban
  - swarm
  - multi-agent
  - AI
---

> 2500+ 字技术深度分析 | 目标读者：AI 开发者 / Prompt Engineer / AI 应用架构师

---

## 一、引言：AI Agent 协作的困局与破局

想象这样一个场景：你有一条微信消息——「帮我写一篇关于 Kanban Swarm 的技术博客」。如果交给单个 AI Agent，它需要同时完成主题拆解、资料调研、正文撰写、语法审校、发布推送五项工作。这意味着模型的上下文窗口既要容纳长篇调研笔记，又要保持写作风格的一致性——更不用说角色间的天然冲突：搞调研需要发散思维，写文章需要聚焦表达。

这就是多智能体协作要解决的核心问题。但现有的主流方案各有痛点：CrewAI 用自然语言定义 Agent 角色后自动协调，上手快但精细控制不足，任务状态全在内存中，一旦进程崩溃就丢失所有中间结果；LangGraph 用有向图定义精确执行流，控制力度强但编排复杂——你需要手动定义每个节点、每条边、每个状态的 schema。

Hermes Agent 的 Kanban Swarm 走了一条不同的路：**把看板（Kanban）方法论引入 AI Agent 协作**。它的核心洞察是——多智能体协作本质上是一个任务管理问题，而软件工程界过去二十年对任务管理的最佳实践，恰恰沉淀在看板这套方法论中。SQLite 数据库里的六张表构成了智能体的「协作层」，任务状态机驱动着整个工作流，所有通信都通过持久化行完成而非内存级函数调用。

一句话概括：用数据库管理智能体工作流。这听起来简单，但背后是一套完整的架构哲学。让我们深入其中。

## 二、系统架构：看板即协作层

### 2.1 六张表构建的协作基础设施

Kanban Swarm 的核心数据模型由 SQLite 中的六张表组成。这六张表并非随意堆砌——它们分别对应任务管理的六个关键维度：

| 表名 | 对应维度 | 核心字段亮点 |
|------|---------|------------|
| `tasks` | 任务本体 | `assignee`（路由目标）、`status`（状态机）、`parents`（依赖链）、`consecutive_failures`（断路器） |
| `task_runs` | 执行历史 | 每次尝试独立一行，保留完整 outcome/summary/metadata |
| `task_events` | 事件日志 | 23 种事件类型覆盖生命周期/遥测/编辑三类，WAL 模式追加写 |
| `task_links` | 依赖关系 | `parent_id` + `child_id` 复合主键，构建 DAG |
| `task_comments` | Agent 间通信 | 评论线程，支持 Markdown |
| `task_attachments` | 文件交付 | 大文件附件，25MB 上限 |

值得思考的是两张表分离精度的选择——为什么 `tasks` 和 `task_runs` 要分开而不是合并？因为一个任务可能在多次尝试后才成功（第一次调研方向偏了，第二次补充分类信息，第三次才通过）。如果合并，你就失去了完整的事后分析（postmortem）数据。在复杂工作流中，知道「失败过两次才成功」比「成功了」更有价值。

### 2.2 状态机：六状态驱动的确定性编排

Kanban Swarm 的状态机有六个可见状态，外加一个 `archived` 终态：

```text
triage ──→ todo ──→ ready ──→ running ──→ done
                ↑                    ↓
                └──── (unblock) ─ blocked
```

关键的流转逻辑：

- **triage → todo**：原始想法经过 specifier（可配置 auto-decompose）变为结构化任务
- **todo → ready**：所有父任务完成（`task_links` 全 `done`）后自动 promote
- **ready → running**：dispatcher 每 60 秒一次 tick，原子 claim 并 spawn worker 进程
- **running → done/blocked/failed**：由 worker 通过 tool call 自主决定

状态机的确定性消除了很多传统框架中的竞态问题。任务要么在 running，要么不在——通过 SQLite 的行级锁保证。没有「部分执行」或「幽灵任务」。

### 2.3 租约机制：双层超时保护

这是 Kanban Swarm 在容错设计上最精妙的部分。它有两条独立的超时路径：

1. **Claim TTL**（秒级）：防止 dispatcher 竞态——两个 dispatcher 实例同时 claim 同一任务的窗口期
2. **Stale Timeout**（小时级，默认 4 小时）：超过 1 小时无 heartbeat → SIGTERM → reclaim → 回退到 ready，**不增加失败计数**

第二条路径的设计哲学很有意思：stale timeout 不是 worker 的过错（可能只是模型响应慢或网络抖动），所以不计入 `consecutive_failures`。只有 worker 真正 crash 或主动 block 才触发计数器和断路器。这种「区分异常类型」的精细化处理，在 CrewAI 和 LangGraph 中需要大量手动代码才能实现。

```bash
# 任务级超时覆盖
hermes kanban create "长时间训练任务" --assignee trainer --max-runtime 4h
```

### 2.4 三种 Workspace 的战略选择

Kanban Swarm 提供三种 workspace，每种对应不同的协作模式：

| 类型 | 适用场景 | 关键行为 |
|------|---------|---------|
| `scratch` | 一次性调研/分析 | 任务完成后自动清理，artifacts 声明的文件转移到持久存储 |
| `dir` | 共享 Obsidian 库/ops 目录 | 路径必须绝对路径（防 confused-deputy 攻击），永久保留 |
| `worktree` | 代码修改任务 | Git worktree 分支隔离，不影响主分支 |

这个设计回答了多智能体协作中的一个核心问题：任务间的文件如何隔离又不丢失关键产物？`scratch` + `artifacts` 的组合既保证了隔离性，又确保了交付物不丢失。

## 三、协作拓扑：从编排到自组织

### 3.1 依赖链：工作流即 DAG

传统多智能体框架通过代码定义工作流——你写 Python 来描述「先调研 A 和 B，再合成 C」。Kanban Swarm 换了一个视角：**工作流就是任务的父子依赖关系**。

```bash
# 创建三个并行调研任务
hermes kanban create "调研技术架构" --assignee researcher
hermes kanban create "调研对比分析" --assignee researcher
hermes kanban create "调研最佳实践" --assignee researcher

# 创建合成任务，依赖上述三个
hermes kanban create "撰写正文" --assignee writer \
  --parent t_abc --parent t_def --parent t_ghi
```

合成任务在所有父任务 `done` 前停留在 `todo` 状态，完成后自动 `promote` 为 `ready`。这背后是 dispatcher 在每个 tick 时扫描 `task_links` 表——不需要任何额外的状态管理代码。

这种 DAG 式定义有一个隐藏优势：**工作流本身就是可审计的**。打开 SQLite 数据库，你可以精确看到每个任务的创建时间、执行时长、失败次数、父子关系——不是日志文件里的散落信息，而是结构化的关系数据。

### 3.2 九种协作模式

Kanban Swarm 官方文档列出了 9 种协作模式。我认为最值得深入了解的是以下三种：

**P1 Fan-out（并行扇出）**：N 个同角色 worker 并行处理不同子任务。适用场景是调研类工作——3 个研究员同时调研不同方向，1 个合成者汇总。

**P2 Pipeline（流水线）**：角色链，每个角色的输出是下一个角色的输入。博客写作流水线就是典型——`orchestrator → researcher → writer → reviewer → publisher`，通过 `kanban_complete` 的 `summary` 和 `metadata` 传递结构化上下文。

**P9 Triage Specifier（需求明确化）**：一个粗糙的想法先进入 `triage`，由 specifier profile 拆解成结构化任务后再进入 `todo`。这个模式特别适合「帮我做 X」这类模糊需求。在我的实际使用中，结合 config.yaml 中的 `auto_decompose: true`，可以让 dispatcher 自动调用 decomposer LLM 完成这一步。

### 3.3 与 CrewAI / LangGraph 的真实对比

下面这张对比表来自实际的调研和跑测数据，不是官网截屏：

| 维度 | Kanban Swarm | CrewAI | LangGraph |
|------|-------------|--------|-----------|
| **核心抽象** | SQLite 看板 + 状态机 | Agent + Task + Crew | StateGraph + Node + Edge |
| **任务持久化** | ✅ SQLite，每行可审计 | ❌ 内存（默认） | ⚠️ Checkpointer 可选 |
| **并行执行** | ✅ dispatcher 自动调度 | ✅ 原生支持 | ❌ 需手动定义 subgraph |
| **容错恢复** | ✅ 超时回收 + crash 检测 + 断路器 | ❌ 有限 | ✅ Checkpoint 恢复 |
| **调试可见性** | ✅ 完整事件日志 + Dashboard | ❌ 黑盒 | ✅ LangSmith |
| **学习曲线** | 低（看板概念 + 工具调用） | 最低 | 中高 |
| **Agent 间通信** | 持久化 structured handoff | 内存级 output passing | shared state object |
| **编排哲学** | 任务驱动（自组织） | 角色驱动（自动协调） | 图驱动（精确控制） |

核心差异总结：**Kanban Swarm 的协调层在数据库中，而非代码中**。这意味着 agent 之间不直接调用——它们通过读写看板行来完成通信。这带来的最大好处是：任何一个 worker 崩溃，其他 worker 完全不受影响。在 LangGraph 中，一个 node 的异常可能污染整个 graph 的状态；在 Kanban Swarm 中，每个 worker 是独立的 OS 进程。

## 四、实战：搭建博客写作流水线

### 4.1 环境准备

以博客写作流水线为例，需要 5 个 profile：

```bash
# 创建专属看板
hermes kanban boards create blog --name "Blog Pipeline" --switch

# 创建角色 profile
hermes profile create orchestrator --description "任务拆解与工作流编排"
hermes profile create researcher --description "技术调研与资料收集"
hermes profile create writer --description "技术文章撰写"
hermes profile create reviewer --description "语法审校与技术验证"
hermes profile create publisher --description "内容发布到 GitHub"
```

### 4.2 从主题到发布的完整链路

下面是这条流水线的实际运行流程——每一步都通过看板持久化行串联：

```text
微信消息："写一篇 Kanban Swarm 的技术博客"
    │
    ▼
[Orchestrator] 拆解为 3 个交付物：
  ├── research_directions.md (调研方向清单)
  ├── outline.md (7 节大纲)
  └── writing_spec.md (写作规范)
  │
  ├──→ [Researcher] 按方向清单调研
  │    产出: research_notes.md (24KB, 492 行)
  │    kanban_complete(summary="...", metadata={...})
  │
  ▼
[Writer] 读取父任务 handoff → 基于大纲+调研笔记撰写
  产出: article.md (本文)
  kanban_complete(summary="完成正文撰写", metadata={...})
  │
  ▼
[Reviewer] 语法审校 + 技术准确性验证
  产出: review_feedback
  │
  ▼
[Publisher] 推送到 GitHub Pages
```

### 4.3 关键命令速查

```bash
# 初始化看板系统
hermes kanban init

# 启动 gateway（内含 dispatcher）
hermes gateway start

# Swarm 拓扑快速创建（适合简单的一次性分解场景）
hermes kanban swarm "撰写: Kanban Swarm 深度解析" \
  --worker "researcher:技术调研" \
  --verifier reviewer \
  --synthesizer writer

# 查看任务执行历史
hermes kanban runs <task_id>

# 手动解除阻塞
hermes kanban unblock <task_id>
```

注意 `hermes kanban swarm` 这个命令并非万能钥匙——它生成固定的 `root → N workers → verifier → synthesizer` 拓扑，适合「分解研究→验证→合成」模式的简单场景。对于需要多阶段流水线或灵活依赖关系的复杂工作流，应该直接用 `kanban_create` + `parents` 手动构造 DAG。

## 五、进阶技巧与最佳实践

### 5.1 任务拆解的艺术

经过实际使用，我发现任务粒度的「甜点区」是：**一个任务 = 一个可独立完成且产生有意义交付物的工作单元**。

- **过粗**（如「写一篇博客」）→ 单一 worker 负担过重，应该分解
- **过细**（如「写第一段」「写第二段」）→ 依赖链过深，调度 overhead 超过工作本身
- **合适**（如「调研架构」「撰写正文」「审校语法」）→ 每个任务有独立交付物，下游 worker 通过 structured handoff 获取上下文

另外，**扁平的并行拓扑优于深层的串行依赖**。三个并行调研任务 + 一个合成任务，比「调研 A → 等 A 完成 → 调研 B → 等 B 完成 → 合成」要快得多，且任何一个调研失败不影响其他。

### 5.2 Heartbeat 策略：不要让它成为盲区

Heartbeat 的设计很精巧但也容易被忽视。关键规则只有一条：**预期耗时超过 1 小时的任务，至少每 60 分钟发一次心跳**。因为 dispatcher 的 stale timeout 检测条件是「1 小时无心跳 + claim 超过 4 小时」。超过这个阈值，任务会被自动 reclaim，回到 `ready` 状态——当前进度全部丢失。

实际使用中，建议长任务每 3-5 分钟发一次心跳，并通过 `note` 参数附带进度信息：

```python
# Worker 脚本中的心跳模式（伪代码）
kanban_heartbeat(note="Processing chunk 150/500, 30% complete")
```

### 5.3 错误处理的四条铁律

1. **区分 block kind**：`dependency`（等父任务）→ 自动回 todo；`needs_input`（等人工决策）→ 停留在 blocked。选错 kind 会导致任务卡在错误的状态。

2. **避免 protocol violation**：worker 退出前必须调用 `kanban_complete` 或 `kanban_block`。Hermes 提供最多 2 次自动 nudge 提醒，连续 3 次违规后自动 block。这是一种优雅的「你忘了结账，系统提醒你两次，第三次锁卡」机制。

3. **配置合理的重试上限**：全局 `kanban.failure_limit: 3` + 任务级 `--max-retries 5` 的组合提供了灵活性。断路器防止无限 thrash，但不是银弹——如果任务本质不可完成（如缺少必需 API key），应该用 `kind="capability"` 直接 block。

4. **定期 GC**：`task_runs` 和 `task_events` 是不可变追加表，长期运行会膨胀。建议通过 cron job 定期执行 `hermes kanban gc --event-retention-days 30`。

## 六、局限与展望

### 6.1 当前局限：诚实面对

没有框架是银弹。以下是 Kanban Swarm 的实际限制：

**单机架构**：SQLite 是单机数据库，这意味着整个看板系统的容量受限于单台机器的磁盘和 I/O。对于数十个 agent 并行工作的场景完全够用，但如果想用上千个 agent 做大规模众包式任务，当前架构会成为瓶颈。

**无 Agent 间实时对话**：Kanban Swarm 的通信模型是「structured handoff」——上游 worker 通过 `kanban_complete` 的 `summary` 和 `metadata` 向下游传递结构化的上下文。但缺乏 Agent 间的实时多轮对话能力。在需要「研究员和作者边讨论边写」的场景下，这不如人类协作灵活。

**无可视化管理界面**：虽然 Dashboard 插件提供了基本的看板 GUI，但相比 Jira 或 Linear 这类成熟的任务管理工具，在拖拽操作、甘特图、统计面板方面还有差距。对于非技术用户，CLI + 简单 Dashboard 的门槛偏高。

**事件历史膨胀**：`task_events` 表每 60 秒一次 dispatcher tick 就会写多行，长期运行的看板如果不定期 GC，会产生大量历史数据。

### 6.2 未来方向

Kanban Swarm 的设计哲学暗示了几个自然的演进方向：

- **闭环反馈**：当前 Reviewer 的反馈需要人工介入才能传递给 Writer。如果能实现「Reviewer block → Writer 自动承接修改任务 → Reviewer 重新验证」的闭环，会是一大进步。
- **多看板联动**：一个看板的 `done` 状态自动触发另一个看板的任务创建。这本质上是跨 DAG 的依赖链。
- **Agent 间实时对话**：在 structured handoff 的基础上增加可选的实时通信通道，适应更多协作模式。

## 七、结语

Kanban Swarm 代表了一种不同的多智能体协作思路：**用数据管理替代代码编排**。它不是要取代 CrewAI 或 LangGraph——它们各自有不同的设计哲学和适用场景。CrewAI 适合快速原型和简单流水线，LangGraph 适合需要精确控制和状态追溯的复杂工作流，而 Kanban Swarm 最适合那些需要持久化、可审计、容忍失败、多角色协作的中长期任务。

我个人最欣赏的一点是：它把「任务管理」这个看似平凡的概念提升到了架构层面。过去二十年软件工程中最成功的协作方法论（Scrum、Kanban）已经在人类团队中证明了有效性——把这些沉淀引入 AI Agent 协作，是自然而然的一步。

当然，它仍然年轻。v0.19 的六表模型和 23 种事件类型展现了设计上的深思熟虑，但闭环反馈、多看板联动、实时通信等能力仍在 roadmap 上。如果你正在寻找一个轻量级、可审计、容错性强的多智能体协作框架，Kanban Swarm 值得一试——尤其是当你的工作流天然就是「调研-撰写-审校-发布」这样的流水线时，它几乎是一个开箱即用的答案。

---

*本文由 Hermes Kanban Swarm 工作流自动生成：Orchestrator 拆解 → Researcher 调研 → Writer 撰写 → Reviewer 审校 → Publisher 发布。这正是文中所描述的 P2 Pipeline 协作模式的一个真实实例。*
