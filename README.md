# CognitiveClaw

一个构建在 OpenClaw 之上的认知型 Agent harness。

CognitiveClaw 的目标不是把 Agent 包装成一个聊天壳，而是给它补上长期协作真正缺的那一层：可治理的记忆结构、可恢复的上下文链路，以及一套能在长周期任务中稳定工作的认知工作流。

它适合把 Agent 用在这些场景里：

- 个人认知操作系统
- 长周期项目协作
- 跨 session 的任务延续与交接
- 需要持续沉淀、检索、复盘的知识工作

## What CognitiveClaw Adds to OpenClaw

CognitiveClaw 保留 OpenClaw 的基础能力，但在其上增加了一组面向长期协作的 harness 设计。

### 1. 三层渐进式记忆架构

把长期记忆拆成三个层次，而不是把所有历史内容堆进一个文件或一次性塞进上下文：

- `SOUL.md`
  沉淀身份约束、底层原则、协作方式和安全边界。

- `MEMORY.md`
  作为轻量索引，只保留长期结论、导航条目和高价值事实。

- `memory/deep/*.md`
  作为深度笔记层，按需创建、按需检索、按需加载。

这套设计解决的是上下文膨胀、长期漂移和历史信息难以回收的问题。目标不是“存更多”，而是“稳定恢复真正重要的信息”。

### 2. 记忆检索与治理链路

除了基础 memory 存储，CognitiveClaw 重点强化了“找回记忆”这条链路：

- 语义检索 + 关键词检索的混合召回
- Query Expansion，降低措辞变化导致的漏召回
- 去重与重排，减少相似结果堆积
- 时间衰减，让近期上下文更容易浮现
- 数据降噪，减少低价值文本污染检索空间

目标是同时提升历史信息召回质量和记忆信噪比，让 Agent 在真实任务中减少跨会话遗忘、误召回和上下文断裂。

### 3. 围绕长期协作的认知 harness

这个仓库不只是在放几份 memory 文件，还包含一套围绕长期协作设计的工作流模块：

- `memory-deposit`
  初始化并检查多层记忆系统，让 transcript、索引、规则和版本管理能够真正串起来。

- `retrieval-enhance`
  为 memory search 增加 query expansion、MMR、temporal decay、cache 和诊断调优流程。

- `noise-reduction`
  清洗 transcript 与运行噪声，提升记忆库信噪比，减少垃圾信息稀释检索质量。

- `save-game` / `load-game`
  为跨 session 项目协作提供存档、读档、handoff 和恢复机制。

这些模块一起作用，解决的不是“能不能记”，而是“能不能在几天、几周甚至更久之后，仍然稳定找回、理解并继续推进工作”。

## Use Cases

- 你希望 Agent 不只是回答问题，而是持续参与决策、复盘和知识沉淀
- 你在做长周期项目，希望它能跨会话恢复项目状态
- 你已经有大量 transcript 或笔记，但默认检索质量不够稳定
- 你想研究 Agent memory architecture、retrieval quality 和 memory governance

## Repository Layout

```text
.
├── SOUL.md
├── MEMORY.md
├── AGENTS.md
├── scripts/
├── skills/
├── references/
├── memory/
│   ├── deep/
│   ├── diary/
│   └── transcripts/
└── background/
```

## Core Components

- `SOUL.md` / `MEMORY.md`
  认知内核与长期索引层

- `scripts/merge-daily-transcript.js`
  将原始 session 数据合并为可读、可治理的 transcript

- `scripts/auto-commit.sh`
  为记忆和配置变更提供基础版本管理兜底

- `skills/`
  提供 memory deposit、retrieval enhance、noise reduction、save/load game 等工作流能力

- `memory/`
  预留 deep notes、diary、transcripts 等长期记忆目录结构

## Design Principles

- 渐进式加载，而不是一次性全量注入
- 索引与正文分离，而不是让长期记忆无限膨胀
- 检索增强与数据治理并重，而不是只堆 embedding
- 把 Agent 的长期稳定性，当成系统设计问题，而不是 prompt 小技巧

## Getting Started

1. 基于这个仓库初始化你的 OpenClaw workspace
2. 根据你的 persona 和使用场景，修改 `SOUL.md`、`USER.md`、`IDENTITY.md`
3. 运行记忆初始化与检索增强相关 skill
4. 在私有环境中接入真实的 memory、transcript 和项目数据

## Notes

- 仓库保留了产品结构、工作流规则和核心脚本，但不包含任何真实个人数据
- 如果要实际投入长期使用，建议在私有仓库中运行和积累真实记忆数据

## Acknowledgement

Built on top of OpenClaw, with additional harness design for memory architecture, retrieval governance, and long-horizon cognitive collaboration.
