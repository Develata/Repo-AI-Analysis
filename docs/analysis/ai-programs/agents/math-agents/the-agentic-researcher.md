---
title: "The Agentic Researcher"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/ZIB-IOL/The-Agentic-Researcher"
category: "ai-programs/agents/math-agents"
tags: ["ai-for-math", "math-agent", "machine-learning", "containers", "shell"]
primary_language: "Shell"
license: "MIT"
stars: 123
forks: 15
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API + pinned source and docs review only"
docker_support: false  # 本字段记载官方已发布的用户镜像，本项目文档提供 Docker 本地构建。
gpu_required: false
estimated_cpu: "无实测"
estimated_memory: "无实测"
estimated_storage: "无实测"
status: active
ratings:
  capability: 3
  usability: 3
  performance: 3
  code_quality: 3
  documentation: 4
  community: 3
  maturity: 2
  extensibility: 3
  security: 2
  recommendation: 3
overall_score: 2.9
sources:
  - "[GH:meta] https://api.github.com/repos/ZIB-IOL/The-Agentic-Researcher 2026-12-27 REST 快照，未归档，Shell，123 stars、15 forks、4 名可见贡献者，open_issues_count=3（1 issue、2 PR），Releases 返回 []。main 最新提交 82d1e3fec5f78863c70c015d2090b9823966e97b（2026-06-02 UTC，合并 #5）。"
  - "[GH:readme] https://github.com/ZIB-IOL/The-Agentic-Researcher/blob/82d1e3fec5f78863c70c015d2090b9823966e97b/README.md#L33-L166 安装和本地构建、五种 CLI、项目规划与续接、GPU 和 Slurm 用法及沙箱免责声明。"
  - "[GH:workflow] https://github.com/ZIB-IOL/The-Agentic-Researcher/blob/82d1e3fec5f78863c70c015d2090b9823966e97b/INSTRUCTIONS.md#L121-L305 数学与计算实验规范、验证脚本和分级记录。同提交 commands/setup_research_plan.md 和 commands/retro.md 规定人类确认目标、续读 report.tex/TODO.md 及复盘写入 REVISION.md。"
  - "[GH:container] https://github.com/ZIB-IOL/The-Agentic-Researcher/tree/82d1e3fec5f78863c70c015d2090b9823966e97b/container 核对 Dockerfile、agentic_researcher.def、build.sh。Docker/Podman 本地构建标记 agentic-researcher:latest，Apptainer 本地构建 SIF，README 和 Releases 未见预构建镜像发布记录。"
  - "[GH:launcher] https://github.com/ZIB-IOL/The-Agentic-Researcher/blob/82d1e3fec5f78863c70c015d2090b9823966e97b/agentic-researcher 根启动器包含工具参数转换、路径解析与范围检查、GPU 和容器运行分支。L752–776、L1040–1105、L1134–1152、L1247–1256、L1310–1335 及 L1395–1401 覆盖 SSH 只读挂载、工作区挂载与环境变量转发。"
  - "[GH:tree] https://api.github.com/repos/ZIB-IOL/The-Agentic-Researcher/git/trees/82d1e3fec5f78863c70c015d2090b9823966e97b?recursive=1 未截断，未见 GitHub Actions 工作流或 Lean 项目。样读 tests/test_podman_support.py（含模拟运行时的回归）与 tests/test_sandbox_script.py（Codex 登录分支）。"
  - "[GH:development] https://github.com/ZIB-IOL/The-Agentic-Researcher/issues/4 提议结构化轨迹及离线重放。https://github.com/ZIB-IOL/The-Agentic-Researcher/pull/6 提议更换沙箱结构，https://github.com/ZIB-IOL/The-Agentic-Researcher/pull/7 修复 Node LTS 选取并在 2026-11-14 更新，两个 PR 截至核查仍开放。"
  - "[GH:security] https://api.github.com/repos/ZIB-IOL/The-Agentic-Researcher/security-advisories 2026-12-27 返回 []。https://github.com/ZIB-IOL/The-Agentic-Researcher/blob/82d1e3fec5f78863c70c015d2090b9823966e97b/LICENSE 的 MIT 文本与 GitHub API 一致。"
  - "[WikiLocal:comparisons] 本地同目录 iteris.md 的计算数学项目定位，以及 danus.md 的证明审阅与事实图定位。"
---

# The Agentic Researcher

> 在容器中运行现有编程智能体，用研究计划、实验日志和核查脚本维持数学或机器学习项目进度。
>
> **状态**: `active` · **总分**: 2.9/5 · **推荐度**: 3/5

## 一句话总结
给希望用现有编程智能体开展数学推导和机器学习实验的研究者一套容器入口与跨会话记录约定 [GH:readme][GH:workflow]。

## 总体评价
项目将通用 agent CLI 接入容器，以人类确认的计划规定目标和预算，用文件维护续接状态。库内核查以实验脚本、反例搜索和证据记录为主，结论由研究者审读。本次未构建容器、调用模型、接入 Slurm 或复现实验，性能与隔离表现均未实测 [GH:readme][GH:workflow][GH:launcher]。

## 推荐度：3/5
面向熟悉容器、能审查实验并提供独立低权限账户的计算数学或机器学习研究者，可用非敏感小项目试评估。使用前核对宿主目录挂载和凭据转发，保留人工审批 [GH:launcher][GH:workflow]。

## 优势
1. 支持 Claude Code、OpenCode、Gemini CLI、Codex CLI 与 pi，共用研究指令模板 [GH:readme][GH:launcher]。
2. 人先确认目标、指标和计算预算，后续会话可以重读实验记录和待办恢复上下文 [GH:workflow]。

## 劣势
1. 配置涉及容器、认证和缓存。不同 CLI 的权限与参数行为需要分别检查 [GH:readme][GH:launcher]。
2. 结构化执行轨迹和离线重放仍是开放提议。现有文件记录可供人工审阅，复跑仍需重建相应环境 [GH:workflow][GH:development]。

---

## 适合什么场景
有人监督的数值、优化或训练实验，尤其是需要记录评估口径、对照试验与未核结论，再从另一会话继续的项目 [GH:workflow]。

## 不适合什么场景
把不可信代码交给带生产凭据的宿主，或要求项目直接交付 Lean 内核可验的证明证书 [GH:launcher][GH:tree]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|------|------|-----------|
| Iteris | 计算数学研究工作区 | 同样覆盖计算实验与跨轮记录，项目状态围绕任务池、事实和验证记录组织 [WikiLocal:comparisons] |
| Danus | 多智能体数学推理与事实图 | 对应研究核查环节，其 worker 和冷启动 verifier 负责提交及审阅自然语言证明 [WikiLocal:comparisons] |

依据同目录既有条目比较工作流定位，本轮未按同一评分框架重审对照项目 [WikiLocal:comparisons]。

---

## 它能做什么
能力 3/5。启动适配的 CLI，生成研究计划、续读 `report.tex` 与 `TODO.md`，把复盘结果写入 `REVISION.md`。数学模板要求推导、验证脚本和证据分级，数值检查只覆盖已运行的用例，模型审读和脚本通过均不足以证明全称命题。固定提交未见内建 Lean 验证链 [GH:readme][GH:workflow][GH:tree]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|------|-----|------|------|------|
| 单机研究会话 | 无实测 | 无实测 | 无实测 | Docker 默认，可选 Podman 或 Linux 上的 Apptainer |
| GPU 实验与多节点 | 无实测 | 无实测 | 无实测 | GPU 透传需宿主驱动。多节点分派需 Apptainer 和有效的 Slurm allocation |

资源效率 3/5，按静态证据暂评。GPU 按实验需要启用。Docker 是上游文档的默认运行路径，用户从 Dockerfile 本地构建 `agentic-researcher:latest`。Wiki 的 `docker_support` 记录官方发布的用户镜像，本轮在上游 README 和 GitHub Releases 中未核实这类镜像。镜像构建、缓存和实验开销未量化 [GH:readme][GH:container][GH:launcher]。

## 上手体验
3/5。README 有安装、构建和配置向导。首次仍需准备容器运行时、构建镜像、处理 CLI 认证并检查挂载，HPC 另需集群配置 [GH:readme][GH:container][GH:launcher]。

## 代码质量
3/5。容器构建和启动分开，核心启动脚本集中处理运行时差异与认证。可见模拟 Podman 及 Codex 登录回归测试，固定树未见 Actions 工作流，本次未运行测试 [GH:container][GH:launcher][GH:tree]。

## 可扩展性
3/5。可通过研究指令、命令模板和启动配置调整流程。适配新的 CLI 或容器运行时需要同步修改 Shell 分支及相关镜像定义 [GH:readme][GH:workflow][GH:launcher][GH:container]。

## 文档质量
4/5。README 覆盖安装、认证、续接和多节点前提，模板详细规定实验记录。权限细节需回查源码，例如真实宿主挂载范围超出 README 沙箱表对工作区的简述 [GH:readme][GH:workflow][GH:launcher]。

## 社区与成熟度
| 维度 | 评分 | 依据 |
|------|------|------|
| 社区活跃度 | 3/5 | 可见 4 名贡献者，main 有已合并的 CLI 适配，11 月仍见维护 PR 更新 [GH:meta][GH:development] |
| 成熟度 | 2/5 | 未见 GitHub Release，main 为 6 月提交，沙箱改版仍在开放 PR [GH:meta][GH:development] |

## 安全与风险
2/5。Docker、Podman 和 Apptainer 启动时可读写挂载工作区，宿主存在 `~/.ssh` 时会只读挂载该目录，已有模型密钥也可能经环境变量传入。建议独立低权限账户、最少挂载并关闭自动批准。MIT 许可证已核对，本次未查到已发布仓库 GHSA，依赖与隔离强度未审计 [GH:launcher][GH:security]。

## 学习价值
可复用的是研究记录格式。将指标与预算写入计划，将实验和脚本结果写入报告，再把未核实结论移入待办，能给后续人类复核留下依据 [GH:workflow]。
