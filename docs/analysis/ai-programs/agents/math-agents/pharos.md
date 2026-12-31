---
title: "Pharos"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/frenzymath/Pharos"
category: "ai-programs/agents/math-agents"
tags: ["ai-for-math", "math-agent", "multi-agent", "fact-graph", "llm-verifier", "codex", "mcp", "python"]
previous_repo: ""
successor: ""
primary_language: "Python"
license: "Apache-2.0"
stars: 59
forks: 9
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API + pinned tree, source and docs review; static only"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实整机需求"
estimated_memory: "未核实整机需求"
estimated_storage: "未核实，随项目产物增长"
status: active
ratings:
  capability: 3
  usability: 2
  performance: 3
  code_quality: 3
  documentation: 4
  community: 2
  maturity: 2
  extensibility: 3
  security: 2
  recommendation: 3
overall_score: 2.7
sources:
  - "[GH:metadata] https://api.github.com/repos/frenzymath/Pharos · 2026-12-27 快照。公开、未归档、Python、Apache-2.0、59 stars、9 forks，贡献者 API 可见 1 人，无 GitHub Release。main 最新提交 745be0711209c779231a1895a0724b3f6db38634（2026-11-30）。"
  - "[GH:prs] https://github.com/frenzymath/Pharos/pulls · 快照中 5 个 open PR、0 个独立 open issue（从 Issues API 剔除 PR）。#3 处理带 Markdown 标题的证明提取，#4 处理提交期间会话结束时保留结果，#5 检查 verifier 输出格式及一致性。"
  - "[GH:readme] https://github.com/frenzymath/Pharos/blob/745be0711209c779231a1895a0724b3f6db38634/README.md · Preview、工作流、人审与 Danus/Rethlas 来源。"
  - "[GH:architecture] https://github.com/frenzymath/Pharos/blob/745be0711209c779231a1895a0724b3f6db38634/docs/architecture.md · 路线板、检查点、角色、事实图、报告与信任边界。"
  - "[GH:setup] https://github.com/frenzymath/Pharos/blob/745be0711209c779231a1895a0724b3f6db38634/docs/getting-started.md · Linux、Python 3.10+、安装依赖、模型接入及 doctor。"
  - "[GH:config] https://github.com/frenzymath/Pharos/blob/745be0711209c779231a1895a0724b3f6db38634/docs/configuration.md · 模型、回合、共享认证和计算资源配置。"
  - "[GH:operations] https://github.com/frenzymath/Pharos/blob/745be0711209c779231a1895a0724b3f6db38634/docs/operations.md · 项目守护、进程状态、停止、恢复与诊断。"
  - "[GH:tree] https://github.com/frenzymath/Pharos/tree/745be0711209c779231a1895a0724b3f6db38634 · 完整 Git tree 静态核对，含模块测试、CLI/MCP 文档和角色契约，未见 CI workflow、根依赖锁或 Docker 交付文件。pyproject.toml 标注 3.1.0、Alpha，LICENSE 为 Apache-2.0。"
  - "[GH:roles] https://github.com/frenzymath/Pharos/blob/745be0711209c779231a1895a0724b3f6db38634/pharos/gateway/roles.py · MCP 工具按角色分配。"
  - "[GH:advisories] https://github.com/frenzymath/Pharos/security/advisories · 2026-12-27 仓库 Security Advisories API 返回空数组。"
  - "[WikiLocal:comparisons] 本地同目录 danus.md、archon.md 的既有定位。"
---

# Pharos

> 用路线板、多个求解会话和事实图管理长程数学研究的预览版系统。
>
> **状态**: `active` · **总分**: 2.7/5 · **推荐度**: 3/5 · 固定提交静态审阅

## 一句话总结
Pharos 为需要并行探索数学猜想的研究者保留路线、失败尝试和证明依赖，由独立会话中的语言模型审核事实入库 [GH:architecture]。

## 总体评价
Pharos 沿用 Danus 的 worker–verifier 与事实图，以及 Rethlas 的求解技能。它将多项目运维、路线状态、断点恢复和论文写作纳入同一套流程。事实入库表示 LLM 审核通过，发表前还需专家逐条核对，Lean 形式化需另行完成 [GH:readme][GH:architecture]。本次证据限于静态审阅，未安装依赖、启动服务、运行模型或复现实验。

## 推荐度：3/5
面向能管理独立 Linux 环境、模型预算和人工复核的数学研究团队，适合用低敏题目限额试用。先观察路线记录能否支持交接，再决定是否启用长时间的自动运行 [GH:config][GH:architecture]。

## 优势
1. 路线板保留每条路径的证据、阻塞和下一步。检查点为主会话提供恢复依据 [GH:architecture]。
2. 事实图记录已接收结论及其依赖，撤销前可预览受影响的后继事实 [GH:architecture]。

## 劣势
1. 完整停止涉及主会话、worker、写作任务和各项服务。仅停 worker 时，运行中的守护进程仍可能拉起任务 [GH:operations]。
2. 未合并的 PR 涉及证明提取、结果保留和输出校验，相关场景应列入试用验证 [GH:prs]。

## 适合什么场景
- 多条研究路线并行推进，期间需要引入专家意见、回看停滞路线或做书面交接 [GH:architecture]。

## 不适合什么场景
- 要求提交 Lean 证明、严格限制推理开销，或无法为自主会话隔离文件与凭据的任务 [GH:architecture][GH:config]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Danus | 自然语言求解、LLM 复核和事实图 | Pharos 沿用其核心，扩展了路线板、多项目运维和论文写作 [GH:readme][WikiLocal:comparisons] |
| Archon | Lean 4 项目级自动形式化 | Archon 围绕 Lean 工具链构建和检查形式化证明。Pharos 组织自然语言研究路线和事实依赖 [WikiLocal:comparisons][GH:architecture] |

依据 `ai-programs/agents/math-agents` 既有条目做定位对比，未按同一 10 维度重审 [WikiLocal:comparisons]。

## 它能做什么
能力 3/5。主 agent 管理路线和任务，worker 提交陈述、证明与前置事实。网关接收复核结论并更新事实图，独立报告与写作会话利用项目记录形成进度报告及论文草稿 [GH:architecture]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 单项目及多 worker | 未核实 | 未核实 | 未核实 | 会话、日志和产物随轮次累积 |

官方路径使用 Linux、Python 3.10+、Bash、tmux 和 Codex，依赖外部模型服务。报告和论文分别另需浏览器和 TeX 工具链。该路径无本地 GPU 要求，未核实官方 Docker 镜像。资源效率暂评 3/5。推理负载取决于会话数量、推理档位与轮数，未实测资源和调用成本 [GH:setup][GH:config][GH:operations]。

## 上手体验
2/5。安装流程准备本地工具链和模型凭据，`doctor` 可诊断接入。使用者仍需区分运维会话与项目主会话，并读懂服务恢复与停机步骤 [GH:setup][GH:operations]。

## 代码质量
3/5。编排、执行、网关、索引和验证按模块分开，各有测试目录。MCP 权限落在角色工具表。固定提交未见 CI workflow 或根依赖锁，本次未运行测试 [GH:tree][GH:roles]。

## 可扩展性
3/5。模型配置、角色契约、技能和 MCP 工具提供调整入口。更改角色权限要修改工具表，未见稳定插件契约 [GH:config][GH:tree][GH:roles]。

## 文档质量
4/5。安装、配置、架构、CLI 与运维文档能串起从初次部署到恢复的流程，也交代了停机范围和权限边界 [GH:setup][GH:tree][GH:operations][GH:architecture]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 2026-12-27 快照为 59 stars、9 forks，贡献者 API 可见 1 人，5 个待合并 PR 显示有限的公开协作面 [GH:metadata][GH:prs] |
| 成熟度 | 2/5 | main 于 2026-11-30 有实质更新。仓库仍标 Preview，清单标 Alpha，暂无 GitHub Release [GH:metadata][GH:readme][GH:tree] |

## 安全与风险
2/5。自主会话绕过 Codex 审批和沙箱，以宿主账户权限运行。MCP 角色限制只作用于工具调用。验证与索引默认监听回环地址，没有面向公网的鉴权层。试用时应隔离工作区、限制账户权限并核对模型服务的数据处理条件。代码为 Apache-2.0，本次未查到已发布的仓库 GHSA，依赖安全未审计 [GH:architecture][GH:config][GH:tree][GH:advisories]。

## 学习价值
可以沿着任务分配、提交审核、事实撤销和检查点恢复，研究多会话如何维持一致的研究记录，以及人工审阅需要回到哪些原始证据 [GH:architecture]。
