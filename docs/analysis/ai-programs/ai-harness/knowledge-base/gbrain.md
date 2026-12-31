---
title: "GBrain"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/garrytan/gbrain"
category: "ai-programs/ai-harness/knowledge-base"
tags: [knowledge-base, rag, agent-memory, markdown, knowledge-graph, mcp, agent-skills, hermes, claude-code, typescript, postgresql]
previous_repo: ""
successor: ""
primary_language: "TypeScript"
license: "MIT"
stars: 34750
forks: 5138
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub REST/GraphQL, release/stable ref, public advisory, pinned docs and source scan, and Hermes upstream docs. Static review only."
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未实测，取决于索引规模与并发"
estimated_memory: "未实测，受引擎和向量索引影响"
estimated_storage: "未实测，需计入 Markdown、数据库及备份"
status: active
ratings:
  capability: 4
  usability: 3
  performance: 3
  code_quality: 3
  documentation: 4
  community: 4
  maturity: 2
  extensibility: 4
  security: 3
  recommendation: 3
overall_score: 3.3
sources:
  - "[GH] https://api.github.com/repos/garrytan/gbrain · 2026-12-27（核验日期按北京时间）REST 核验，创建于 2026-04-05，TypeScript、MIT、未归档，34,750 stars、5,138 forks。重查的 open_issues_count=1,557（含 PR）。同日 GraphQL 快照为 1,178 条开放 issue、379 条开放 PR。"
  - "[GH:release] https://github.com/garrytan/gbrain/releases/tag/v0.60.889.0 · 2026-12-26 发布。所查列表还含 v0.60.887.0 与 v0.60.888.0（预发布）。12-27 GraphQL latestRelease=v0.60.889.0，Git 远端 stable tag 解引用至 a22b8ec5c34d0762ec82bb6c5f60031b88be107b。Release 资产含 darwin-arm64、linux-x64 与 SHA256SUMS。"
  - "[GH:issues] 2026-12-27 开放 issue 抽样：https://github.com/garrytan/gbrain/issues/14574（事实恢复影响其他页）、https://github.com/garrytan/gbrain/issues/14551（大库限日期向量查询超时）、https://github.com/garrytan/gbrain/issues/14573（大页保存等待扫描）、https://github.com/garrytan/gbrain/issues/14570（标记为 agent-filed 的测试波动）。PR https://github.com/garrytan/gbrain/pull/14593 已合并（实验 Rust 引擎并发改进）。这些是查询时的报告和合并记录。"
  - "[GH:advisory] https://github.com/garrytan/gbrain/security/advisories/GHSA-w75f-h78f-rh4c · 仓库公开公告 API 抽查，2026-11-10 发布，low，远程搜索有可能返回私有页，影响 < 0.60.634.0，修复于 0.60.634.0。"
  - "[GH:source] https://github.com/garrytan/gbrain/tree/a22b8ec5c34d0762ec82bb6c5f60031b88be107b · 同提交浅克隆静态检查 package.json、LICENSE、CONTRIBUTING.md、src/core/engine-factory.ts、引擎与 MCP 源码路径、.github/workflows/test.yml 与发行工作流路径、CI/test Compose 和 tests/docker/Dockerfile。未执行上游安装、测试或安全验证。"
  - "[GH:plugin] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/.claude-plugin/plugin.json · 声明 skills、MCP 和 UserPromptSubmit hook。"
  - "[Docs] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/README.md · 安装、默认无 key、本地和托管边界及上游基准限定。"
  - "[Docs:engines] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/docs/ENGINES.md · PGLite 和 PostgreSQL 部署建议及向量索引限制。"
  - "[Docs:record] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/docs/architecture/system-of-record.md · 文件权威、数据库派生与 DB-only 数据的恢复边界。"
  - "[Docs:rust] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/docs/architecture/rust-roadmap.md · 旧实验 addon、搁置的 PG sidecar 方案和开发中的 rust-next。"
  - "[Docs:stable] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/docs/STABILITY.md · stable 承诺范围、弃用窗口、隐私与升级测试边界。"
  - "[Docs:hermes] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/docs/mcp/HERMES.md · stdio、SOUL.md、每轮 hook、配置与工具列表边界。"
  - "[Hermes:host] 2026-12-27 核验 https://github.com/NousResearch/hermes-agent/blob/9fb552feaae4f3bc032aeb30bec82941bb96f105/apps/docs/content/en/user-guide/features/mcp.md#L60 与同文件 L128，记录 hermes mcp add 的工具筛选入口及 tools.include。"
  - "[Docs:security] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/docs/SECURITY.md · 本机 owner、私有页、配置的 embedding provider、forget/purge 与备份边界。根目录 SECURITY.md 描述私报及发行证明。"
  - "[Docs:retrieval] https://github.com/garrytan/gbrain/blob/a22b8ec5c34d0762ec82bb6c5f60031b88be107b/docs/architecture/RETRIEVAL.md · 向量、词法、RRF 及类型化边检索。"
  - "[Docs:llm-wiki] https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f · Karpathy 的 LLM Wiki 设计说明，原始来源、持续维护的 Markdown wiki 与 schema 三层。核验于 2026-12-27。"
  - "[WikiLocal:comparisons] 定位依据为本地 knowledge-base/ragflow.md 与 knowledge-base/understand-anything.md。Understand Anything 的 LLM Wiki 功能另核对 https://github.com/Lum1104/Understand-Anything/blob/26edf61856fa476e466bda1814819a266a293c47/README.md 。"
---

# GBrain

> 面向 agent 的 Markdown 知识库，支持类型化关系检索、来源引用和跨会话记忆写入。
>
> **状态** `active` · **总分** 3.3/5 · **推荐度** 3/5
> **核验版本** `v0.60.889.0`（`a22b8ec5`）。证据限源码、文档及 GitHub 快照，运行表现待实测。

## 一句话总结

适合想让多个 agent 从同一批 Markdown 决策与笔记找回原始依据的个人开发者。 [Docs]

## 总体评价

最有价值的是把人可编辑的资料、来源引用和跨会话检索接起来。恢复时要按状态来源区分 Markdown 和数据库。共享脑库还涉及写权限、隐私和发布版本管理。 [Docs:record] [Docs:security] [Docs:stable]

## 推荐度：3/5

个人开发者或小团队可用独立脑库和非敏感样本试用。先验收来源引用、事实更新后的召回和数据库恢复，再判断是否扩大范围。开放 issue 涉及事实恢复及大库查询，现阶段宜限制生产范围。 [GH:issues] [Docs:record]

## 优势

1. 默认 PGLite 模式可离线做关键词检索与图查询，试验无需模型账户。 [Docs]
2. 文件型资料可用普通 Markdown 工具编辑，检索和图索引可从保留的文件重建。 [Docs:record]
3. Claude 插件把 skills、MCP 和 `UserPromptSubmit` hook 一起交付。Hermes 有独立的接入与提示注入路径。 [GH:plugin] [Docs:hermes]

## 劣势

1. 数据库独有事实、修订历史和凭据需要独立备份和恢复演练。 [Docs:record]
2. 大页保存及大库日期过滤有公开失败或超时报告。上游的部分检索评测使用付费向量、reranker 或独立实验 harness，结果的适用范围比默认配置窄。 [GH:issues] [Docs]

## 适合什么场景

- 用同一套项目笔记支持不同 agent，跨会话查询时要求指出出处。 [Docs]
- 用独立的本地脑库实验决策更新、旧事实退役与来源回溯。 [Docs] [Docs:record]

## 不适合什么场景

- 需要立刻启用含客户或员工敏感记录的远程共享记忆。部署前需验收成员隔离、模型数据去向和完整恢复。 [Docs:security] [GH:advisory]
- 升级期间要求持续服务的大型实例。上游的稳定承诺明确排除了超大脑库升级体验。 [Docs:stable]

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| RAGFlow | 文档解析、入库与检索问答平台 | RAGFlow 侧重 PDF、Office 与表格等多格式文档，以及检索问答管线。GBrain 侧重 Markdown 知识页、实体关系和跨会话写回。 |
| Understand Anything | 面向代码库和知识库的图谱工具 | 其 `/understand-knowledge` 将已有 LLM Wiki 转为可浏览图谱。GBrain 让 agent 在同一知识库里查页、沿关系回溯来源并写入事实。 |

表中按 `ai-programs/ai-harness/knowledge-base` 的同类范围比较项目定位，Understand Anything 的 LLM Wiki 功能另据固定版本的 README 核实。对照项目未按本轮十维度重审。 [WikiLocal:comparisons]

Karpathy 的 LLM Wiki 方案让 LLM 从原始资料持续编写和修订互相链接的 Markdown 页面。GBrain 对文件型知识直接以 Markdown 和 frontmatter 为权威来源，以数据库承载可重建的索引及独有状态。配置 embedding 后，GBrain 可在查询时走混合检索。比较两者时，可分别看知识如何写入和修订，以及查询如何找到证据。 [Docs:llm-wiki] [Docs:record] [Docs:retrieval]

## 它能做什么

**评分 4/5。** 导入后可按词条查页，沿双链和 frontmatter 形成的类型化关系查找上下文。配置 embedding 后可走向量与关键词的混合检索路径。MCP 和 CLI 提供记忆读写入口。面向大库、多用户与托管环境要另验收权限及运维。 [Docs] [Docs:retrieval] [Docs:engines]

## 运行环境与资源占用

**性能 3/5。** 本地少了一套常驻数据库服务。PGLite 的 WASM 内存限制会约束大型向量索引，PostgreSQL 路径另有大页写入和日期过滤的公开性能报告。 [Docs:engines] [GH:issues]

| 场景 | CPU | 内存 | 磁盘 | 说明 |
|---|---|---|---|---|
| 本地试用 | 未测 | 未测 | Markdown 和本地 DB | PGLite，先做 keyless 查询 |
| 大库或共享 | 未测 | 未测 | 数据库、索引与备份 | PostgreSQL + pgvector，按页大小和并发压测 |

源码安装文档列 macOS/Linux 与 Bun 1.4.4+。核验到的编译资产为 `darwin-arm64` 和 `linux-x64`，基本路径无需 GPU。仓库提供 CI 和测试用 Docker 配置，本轮在发行资产与安装文档中未确认官方用户镜像。托管服务单独运营。 [Docs] [GH:release] [GH:source]

## 上手体验

**评分 3/5。** 可先在独立环境用上游的离线示例验证检索和来源，再接宿主。README 提醒 npm 上的同名包无关。按 GBrain 文档，`gbrain setup hermes` 会注册 stdio MCP，并可更新 `SOUL.md` 和每轮 hook，已有 hook 的场景会打印手工配置指引。Hermes 自身提供工具选择，接入时应一起检查配置差异和可用工具。 [Docs] [Docs:hermes] [Hermes:host]

## 代码质量

**评分 3/5。** 引擎接口与工厂独立，工厂按配置构造引擎并按需附加 shadow。清单提供 unit、E2E 与 guard 脚本入口。事实恢复仍有缺陷报告。现行 PGLite／PostgreSQL 引擎、实验 Rust addon、开发中的 `rust-next/` 并行演进，带来额外维护成本。 [GH:source] [Docs:rust] [GH:issues]

## 可扩展性

**评分 4/5。** 可通过 MCP 或 CLI 接不同宿主，选择本地或 PostgreSQL，并通过插件 skills 和 hooks 配置何时读写记忆。引擎接口和 TypeScript exports 提供源码扩展入口，稳定协议以 stable 文档列明的表面为准。 [GH:source] [GH:plugin] [Docs:engines] [Docs:stable]

## 文档质量

**评分 4/5。** 提供快速启动、引擎、Hermes 集成、安全和恢复边界。上游明确标注部分评测与默认配置的差异。实际接入需要结合安装、宿主和权限文档阅读。 [Docs] [Docs:hermes] [Docs:record] [Docs:security]

## 社区与成熟度

| 维度 | 评分 | 依据 |
|---|---|---|
| 社区活跃度 | 4/5 | 2026-12-27 快照为 34,750 stars、5,138 forks，有近期合并和发行。贡献指南限定外部代码进入主线的方式，部分 issue 由 agent 或 CI 提交。 [GH] [GH:source] [GH:issues] [GH:release] |
| 成熟度 | 2/5 | 0.x 快速迭代，已形成有范围的 stable 弃用承诺。同期 GraphQL 为 1,178 条开放 issue 与 379 条开放 PR，抽样包含事实恢复与大库问题。 [GH] [GH:issues] [Docs:stable] |

## 安全与风险

**评分 3/5。** 公告 GHSA-w75f-h78f-rh4c 指出旧版本远程搜索可能返回私有页，GitHub 标为 low，影响 `< 0.60.634.0`，修复版本为 `0.60.634.0`。本次只核对公告，当前部署的隔离效果仍待验收。 [GH:advisory]

本机 owner 可读写整个脑库。上游安全文档指出，私有页仍可发送给已配置的 embedding provider，`forget` 只抑制召回，Git 历史和备份有各自的保留周期。 [Docs:security]

`--advertise verbs` 是 `gbrain serve` 的工具发现选项。接入 Hermes 时，应分别核查 GBrain 服务端的工具范围与 Hermes 侧实际启用的工具。 [Docs:hermes] [Hermes:host]

仓库采用 MIT，托管服务的数据条款需单独评估。 [GH:source] [Docs]

## 学习价值

可沿「Markdown 页 → 解析与索引 → 检索及引用 → 会话写回」追一条决策，观察事实更新、撤回和来源如何协作。再对照 Rust 路线图，研究文件型权威与数据库状态并存时的恢复义务，以及未来切换到单一事务权威的验收条件。 [Docs:record] [Docs:retrieval] [Docs:rust]
