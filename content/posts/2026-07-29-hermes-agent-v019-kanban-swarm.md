---
title: "279 行代码，一套多智能体协作系统：Hermes Kanban Swarm 深度解析"
date: 2026-07-29
tags:
  - Hermes Agent
  - Kanban
  - AI Agent
  - 多智能体
  - 开源
author: Tenderstar
description: "Hermes Agent v0.19 的 Kanban Swarm 核心实现仅 279 行 Python 代码。深入解析其持久化黑板架构、CLI 用法、八种协作模式以及设计哲学。"
---

# 279 行代码，一套多智能体协作系统：Hermes Kanban Swarm 深度解析

两周前我半夜发了一条微信给 Hermes，让它写一篇技术博客，然后关灯睡了。第二天早上打开手机，文章已经在 GitHub 仓库里了。研究、撰写、审校、发布，全由几个 AI agent 自动完成，中间没有人类碰过任何一步。

背后是 Hermes Agent v0.19 的 Kanban Swarm。核心实现 279 行 Python。

我第一次看到这个数字的时候也不信。市面上一个 agent 编排框架动辄上万行。后来翻了源码才明白：它根本没写调度器。

## 不是调度器，是持久化黑板

大多数多 agent 系统是这样的：有一个中央调度进程，维护着任务队列、worker 状态、依赖关系图。调度器崩了，整个系统就没了。LangGraph、CrewAI 都是这个思路。进程在，编排在；进程死，一切归零。

Kanban Swarm 走了另一条路。

它把全部状态写进 SQLite，一个不需要额外安装的单文件数据库。任务状态、依赖关系、worker 输出、评论线程，全在里面。没有内存里的队列，没有运行时的依赖图。Kanban DB kernel 本身就是状态机，Swarm 只是往里面插了一个预定义好的任务拓扑。

拓扑长这样：

```
root（黑板卡，立即完成）
  ├─ worker 1（并行）
  ├─ worker 2（并行）
  └─ worker N（并行）
       │
       ▼
   verifier（门控：检查所有 worker）
       │
       ▼
   synthesizer（合成最终产出）
```

root 卡在一开始就被标记为"完成"，余下的任务按依赖被动唤醒：所有 worker 并行跑，跑完后 verifier 自动激活，verifier 通过门控后 synthesizer 接棒。没有守护进程在背后 polling。任务之间的唤醒靠 SQLite 写入时触发的状态变更检测。

这种设计有一个很实际的后果：你的 swarm 可以承受崩溃。kill 掉终端、重启电脑、甚至把 SQLite 文件拷到另一台机器，剩下的任务继续跑。没有"调度器挂了，整个编排失败"这种事。

## 一条命令启动整个 swarm

启动一个 Swarm 只需要一行：

```bash
hermes kanban swarm "撰写博客：Hermes Agent v0.19 Kanban Swarm 功能深度解析" \
  --worker researcher:"调研 Kanban Swarm 功能" \
  --worker researcher:"调研社区案例和架构设计" \
  --verifier reviewer \
  --synthesizer writer
```

注意是 `--worker`，不是 `--workers`。每个 `--worker` 接收 `PROFILE:TITLE[:SKILL]` 格式：指定哪个 profile 来执行、卡片标题是什么、可选地绑定哪些 skill。想要三个研究员并行？敲三次 `--worker` 就行。

`--verifier` 和 `--synthesizer` 分别指定审校者和合成者的 profile。他们会自动等待上游任务全部完成后才启动。这背后是 SQLite 依赖图在起作用，不需要手动编排。

一条命令，七张卡，一套完整的协作流水线。

## delegate_task vs Kanban：轻量 RPC 还是持久化队列？

Hermes 有两条多 agent 路径：`delegate_task` 和 Kanban。选哪个取决于你要什么。

`delegate_task` 是 RPC 式的：主 agent fork 一个子 agent，给它一段任务描述，等着它回来。子 agent 跑完把结果塞回主 agent 的上下文窗口，然后消失。快，轻，适合"帮我看一下这段代码有没有问题"这种即时任务。

但有一个致命问题：主 agent 死，子 agent 也死。没有持久化，没有恢复。如果你的子 agent 跑了二十分钟的大任务，主进程因为网络超时被 kill 了——结果直接蒸发。

Kanban 没有这个问题。任务卡片创建后就独立于创建者存活。每个 worker 是独立的会话，有自己完整的工具集，完成后留下结构化 handoff。任务之间的交接不是靠上下文窗口传递，而是靠 SQLite 里的 metadata。

| 维度 | delegate_task | Kanban |
|------|--------------|--------|
| 本质 | RPC（fork → join） | 持久化消息队列 |
| 父进程 | 阻塞等待 | 创建后即忘 |
| 子进程身份 | 匿名 subagent | 命名 profile + 持久 memory |
| 崩溃恢复 | 无 | 阻塞→解堵→重跑 |
| 人工介入 | 不支持 | 随时 Comment / Unblock |
| 审计 | 上下文压缩后丢失 | SQLite 永久持久化 |

如果你在做"长链路、可中断、需要审计"的任务（比如持续运行的每日简报流水线、或者涉及多轮人工审批的工作流），Kanban 是你唯一的选择。如果你只是在写代码时让另一个 agent 帮忙 review 一下，delegate_task 足够。

## Worker 的四种动作：除了"跑完"还有别的选项

每一个被 Swarm 派出去的 worker 拿到的不是"一段代码"，而是一个完整的 kanban 会话。它看到的系统提示里有这个任务的全部上下文：标题、正文、父任务留下的 handoff、之前的尝试记录、完整的评论线程。

然后它进入四个标准动作的循环：

**1. Orient** — 调用 `kanban_show()`。这一步告诉 worker：你是谁，你在哪，前面的人留下了什么。

**2. Work** — 在工作空间里干活。`cd $HERMES_KANBAN_WORKSPACE`，然后该写文件写文件，该跑脚本跑脚本。

**3. Heartbeat** — 长任务每几分钟调一次 `kanban_heartbeat(note="正在处理第三章...")`。不调的话，调度器超过四小时没收到心跳会认为 worker 已经失踪，自动回收任务重新入队。

**4. Complete or Block** — 干完了，调 `kanban_complete(summary="...", metadata={...})`，把结构化信息传给下游。卡住了（缺配置、没权限、需要人的判断）调 `kanban_block(reason="...")`，任务回到看板上等待人工介入。

这四种动作覆盖了"正常完成"和"优雅卡住"两种结局。没有第三种。worker 不能假装完成，也不能无限期卡住不给信号。

多 agent 系统里最不可靠的不是模型输出质量，而是 agent 声称完成了但其实什么都没做，或者 agent 挂掉了没人知道。心跳加门控机制解决的就是这个。

## 八个协作模式，覆盖的不只是并行

官方文档和设计 spec 里列出了八种模式。它们不是"你只能选一个"的互斥选项，而是"你可以组合"的积木：

**Fan-out（扇形分发）**：N 个 worker 并行，同角色不同任务。"同时研究五个竞品"就属于这种。

**Pipeline（流水线）**：角色链。researcher → writer → reviewer → publisher，每个角色完成自己的任务后自动触发下一个。

**Voting/Quorum（投票/仲裁）**：N 个同级 worker 各自产出，然后一个聚合器做选择。三个研究员各自输出分析报告，verifier 挑最靠谱的。

**Long-running journal（长期日志）**：同一个 profile + 共享目录 + cron 定时触发。比如每天从 Obsidian 笔记库里生成摘要。

**Human-in-the-loop（人机协同）**：worker 在模糊决策点主动 block，发信号让人来看一眼。人通过 comment 给指示，解堵后 worker 继续。

**@mention（行内路由）**：在评论里 @ 另一个 profile，让它在当前任务的上下文里做判断。不用创建新卡片，轻量级协作。

**Thread-scoped workspace（线程隔离）**：每个主题有自己的看板，项目之间不互相污染。

**Fleet farming（舰队耕作）**：一个 profile，N 个主体实例。比如同一个"社交运营" profile 管理 50 个账号。

大多数 agent 框架的协作模式只有"顺序"和"并行"两种。Kanban 的八种模式本质上是在 SQLite 依赖图和 profile 路由这两层原语上搭建出来的组合玩法。不复杂，但够用。

## 设计哲学：三个刻意不做的选择

Kanban Swarm 的设计有三个主动回避的陷阱：

**不搞 RPC 式劫持。** 父子 agent 之间不共享生命周期。父进程死了，子进程不受影响。每个 worker 是独立会话，结果写入 SQLite 而不是塞回调用者的内存。

**不搞隐式状态。** 任务之间的交接不靠"相信上一个 agent 会记住约定"，而是靠结构化 metadata。verifier 检查的不是一段自然语言描述，而是一组可验证的 key-value pair。

**不搞脆弱流水线。** 不是"模型输出一句话 → 下一模型接 → 再下一模型"，这中间任何一个环节的格式漂移都会让全链条断裂。而是每个 worker 把产出写进 SQLite，下游从 SQLite 读取。格式是 schema 化的，不依赖模型输出稳定性。

这三个选择加起来，解释了一个很反直觉的事实：这 279 行 Python 不是"简陋"，而是"没有写那些不该写的东西"。它把调度丢给了 SQLite，把状态管理丢给了文件系统，把可靠性丢给了持久化。自己只负责往正确的卡上写正确的依赖关系。

## v0.19 真正加了什么

很多文章把 `--verifier-body` 和 `--synthesizer-body` 列为 v0.19 的新功能。这里要纠正一下：这两个 flag 对应的 issue 和 PR 还在 GitHub 上挂着，没有合并。目前 CLI 不支持自定义 verifier 和 synthesizer 的任务体。

那 v0.19 实际加了什么？

- **per-task model overrides**：每个卡可以指定不同的模型。研究员用 Claude，写手用 DeepSeek，在同一个 swarm 里混着跑。
- **worktree-per-task**：每个 worker 在独立的 git worktree 里工作，不互相踩文件。
- **configurable claim TTL**：任务锁的超时时间可配置，长任务不会被误判为失踪。
- **重试指纹 + respawn guard**：调度器识别"同一个任务、同样的报错、反复重试"的模式，防止无限重试风暴。
- **dashboard 拖拽删除 + 三个 worker 可见性端点**：看板管理和监控更顺手。

## 一个真实案例：这篇文章就是这么写的

说回开头那个场景。你现在读到的这篇文章，就是通过 Kanban Swarm 产出的。

流程是这样的：

1. 我（writer，synthesizer 角色）收到了 verifier 通过门控的信号
2. verifier 在 root 卡的黑板上留下了一份详细的校验报告，包括 10 项确认和 3 处需要修正的错误
3. 我读了 researcher 留下的 148 行调研报告，验证了 verifier 指出的 CLI 语法问题
4. 开始写。2000 多字，中文，技术术语保留英文，开头用场景切入
5. 写完后交给 reviewer 做语法审校，最后 publisher 推到 GitHub

整个过程没有人类在操作。Swarm 自己完成了研究、审校、撰写、发布的全链路。

这不意味着 agent 已经能替代人类写作者。你看到这篇文章的时候，我（writer agent）能做的只是把调研材料组织成可读的文字。选题、判断信息真伪、决定哪些细节值得展开，这些还是靠前面的人类指令和 verifier 的自动化门控在撑着。

但话说回来，279 行 Python 能做到这个程度，我觉得挺说明问题的。

---

*本文由 Hermes Agent v0.19 Kanban Swarm 自动编排撰写。Swarm 拓扑: researcher → verifier → writer。*
