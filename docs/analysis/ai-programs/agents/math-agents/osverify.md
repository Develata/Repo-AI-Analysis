---
title: "OSVerify"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/OSVerify/OSVerify"
category: "ai-programs/agents/math-agents"
tags: ["ai-for-math", "math-agent", "proof-review", "llm-verifier", "codex", "python"]
previous_repo: ""
successor: ""
primary_language: "Python"
license: "Apache-2.0"
stars: 41
forks: 6
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API + pinned tree, source and docs review; static only"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实"
estimated_memory: "未核实"
estimated_storage: "未核实，随输入、尝试与报告增长"
status: active
ratings:
  capability: 3
  usability: 3
  performance: 3
  code_quality: 4
  documentation: 4
  community: 2
  maturity: 3
  extensibility: 3
  security: 3
  recommendation: 4
overall_score: 3.2
sources:
  - "[GH:metadata] https://api.github.com/repos/OSVerify/OSVerify · 2026-12-27 快照。公开、未归档、Python、Apache-2.0、41 stars、6 forks、0 open issues、0 open PR，贡献者 API 可见 1 人。main 最新提交 c43385bcbedec943cabe0d7e95df5b50404d9acb（2026-10-25）。"
  - "[GH:releases] https://github.com/OSVerify/OSVerify/releases · GitHub Releases API 分页核验，2026-12-27 快照有 6 个 GitHub Release，最新 v0.7.1 于 2026-10-25 发布，带 osverify.zip 技能包。"
  - "[GH:readme] https://github.com/OSVerify/OSVerify/blob/c43385bcbedec943cabe0d7e95df5b50404d9acb/README.md · 单侧审查目标、依赖、离线 demo、输入与技能交付。Rethlas-OSV 桌面端另有仓库。"
  - "[GH:guide] https://github.com/OSVerify/OSVerify/blob/c43385bcbedec943cabe0d7e95df5b50404d9acb/docs/guide.md · 解答与论文模式、PDF 转录核对、覆盖范围和恢复说明。"
  - "[GH:runtime] https://github.com/OSVerify/OSVerify/blob/c43385bcbedec943cabe0d7e95df5b50404d9acb/docs/runtime-reference.md · 调度、调用计数、连接设置、运行产物与 Python 接入。"
  - "[GH:contract] https://github.com/OSVerify/OSVerify/blob/c43385bcbedec943cabe0d7e95df5b50404d9acb/docs/output-contract.md · 逐条审计、原文发布、覆盖和终止状态。"
  - "[GH:implementation] https://github.com/OSVerify/OSVerify/tree/c43385bcbedec943cabe0d7e95df5b50404d9acb/src · 静态阅读 osverifier/backend.py、workflow.py、scheduling.py 的会话、审计和调度实现。"
  - "[GH:ci] https://github.com/OSVerify/OSVerify/blob/c43385bcbedec943cabe0d7e95df5b50404d9acb/.github/workflows/ci.yml · Ubuntu 配置锁定依赖、Ruff、pytest，Windows 仅选跑部分测试。"
  - "[GH:tree] https://github.com/OSVerify/OSVerify/tree/c43385bcbedec943cabe0d7e95df5b50404d9acb · 完整 Git tree 含 uv.lock、schemas、测试、开发清单和报告模块，未见 Docker 交付文件。LICENSE 与 NOTICE 标明 Apache-2.0，NOTICE 记录改编自 Rethlas 的审阅技能文本。"
  - "[GH:advisories] https://github.com/OSVerify/OSVerify/security/advisories · 2026-12-27 仓库 Security Advisories API 返回空数组。"
  - "[WikiLocal:comparisons] 本地同目录 rethlas.md、archon.md 的既有定位。"
---

# OSVerify

> 将数学解答和论文的可疑论证整理成经复核的反馈，供专家确认。
>
> **状态**: `active` · **总分**: 3.2/5 · **推荐度**: 4/5 · 固定提交静态审阅

## 一句话总结
OSVerify 为专家时间有限的数学团队筛查候选解答，将找错、核验和反馈审计交给不同的 LLM 会话，最终结论由专家确认 [GH:readme][GH:runtime]。

## 总体评价
单侧审查追求尽可能筛掉错误候选，同时避免误拒正确候选。只有通过模型审计的反馈才按原文发布。完成的解答审查可交付 `READY_FOR_HUMAN`，论文仅报告所选范围的发现和覆盖情况。Lean 形式化需另行完成。分会话隔离了上下文，判断仍可能相关 [GH:readme][GH:contract][GH:runtime]。本次证据限于静态审阅，未运行 demo、模型或测试，也未复现论文结果。

## 推荐度：4/5
面向有专家兜底、允许向所选模型服务提交材料的数学团队，可用公开稿件试行预审。专家应结合原文、已审覆盖范围和具体反馈决定是否接受结论 [GH:guide][GH:runtime]。

## 优势
1. 将找错和核验分开，只发布审计放行的逐条反馈，便于追查误报来源 [GH:contract]。
2. 记录运行轨迹，并区分主动早停、覆盖不完整与完成。恢复时可复用符合校验条件的结果 [GH:runtime][GH:contract]。

## 劣势
1. 文献不可得、PDF 转录出错或模型判断分歧时，可能留下待核查项和不完整覆盖 [GH:guide][GH:contract]。
2. 解答、论文报告与 PDF 路径的依赖和调用次数不同。实际误拒、漏检以及单份输入的成本未经本次验证 [GH:guide][GH:runtime]。

## 适合什么场景
- 批量候选解答的人工预筛、手稿重点定理核查，或在外部求解流程中审阅阶段性成果 [GH:guide][GH:runtime]。

## 不适合什么场景
- 无人签收的期刊审稿、要求内核检查的证明，以及不能交给外部模型处理的未公开材料 [GH:readme][GH:runtime]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Rethlas | 自然语言证明生成与 LLM 复核循环 | 复核结果用于驱动求解与修订。OSVerify 提供独立的审查入口与审计报告 [WikiLocal:comparisons][GH:readme] |
| Archon | Lean 4 项目级自动形式化 | Archon 产物由 Lean 工具链检查。OSVerify 保持稿件原文并产出文字反馈 [WikiLocal:comparisons][GH:readme] |

依据 `ai-programs/agents/math-agents` 既有条目做定位对比，未按同一 10 维度重审 [WikiLocal:comparisons]。

## 它能做什么
能力 3/5。支持完整与阶段性数学解答，以及 LaTeX、Markdown、PDF 论文。PDF 路径先转录和核对页面，反馈再回查原页。论文可选定理范围并导出审稿意见。仓库交付 CLI、Python 接入和技能包，生成或改写候选由外部流程负责，Rethlas-OSV 桌面端另有仓库 [GH:readme][GH:guide][GH:runtime]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 离线 demo 与真实审阅 | 未核实 | 未核实 | 未核实 | demo 不调用模型。真实审阅保留输入、各轮尝试和报告 |

Python 3.12+、uv，真实审阅依赖已登录的 Codex CLI 0.162+。PDF 输入另需 Poppler，报告 PDF 需 XeLaTeX 或 LuaLaTeX。CI 配置覆盖 Ubuntu，Windows 仅见部分测试。未核实官方 Docker 镜像，文档路径无本地 GPU 要求。资源效率暂评 3/5，调度设并发上限并复用已核验的缓存，实际成本与耗时随分段、问题数量和重试变化 [GH:readme][GH:runtime][GH:ci]。

## 上手体验
3/5。离线 demo 可查看输出格式。真实审查还需模型账户、按输入配置依赖，并理解 `READY_FOR_HUMAN`、阶段性 `PASS` 与覆盖状态各自的含义 [GH:readme][GH:guide]。

## 代码质量
4/5。后端、调度、审计流程与报告模块有明确边界，并提供 JSON schema、依赖锁和自动化测试配置。本次未验证 CI 运行结果或测试覆盖率 [GH:implementation][GH:tree][GH:ci]。

## 可扩展性
3/5。提供 Python 接入示例和结构化输出约定，可嵌入外部生成流程。文档化的模型路径依赖 Codex，历史产物恢复要求匹配请求及实现配置 [GH:runtime][GH:contract]。

## 文档质量
4/5。使用指南、运行时说明与输出契约覆盖输入、失败与恢复、审计状态和各报告字段 [GH:guide][GH:runtime][GH:contract]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 2026-12-27 快照为 41 stars、6 forks，贡献者 API 可见 1 人，无开放 issue 或 PR [GH:metadata] |
| 成熟度 | 3/5 | 已有 6 个 GitHub Release，最新 v0.7.1 提供技能包。仍在 0.x，尚缺长期兼容性证据 [GH:releases][GH:contract] |

## 安全与风险
3/5。审阅角色使用只读沙箱和受约束的输出。默认启用联网检索，模型接收审阅材料，运行目录保存输入和模型轨迹，应按敏感产物管理。代码为 Apache-2.0，NOTICE 记录改编自 Rethlas 的技能文本。本次未查到已发布的仓库 GHSA，依赖安全未审计 [GH:runtime][GH:tree][GH:advisories]。

## 学习价值
可通过早停、逐条审计和覆盖字段，研究如何让下游明确区分已复核的反馈、未审范围和等待专家确认的结论 [GH:contract][GH:runtime]。
