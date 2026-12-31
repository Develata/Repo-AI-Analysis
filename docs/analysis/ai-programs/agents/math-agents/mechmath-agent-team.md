---
title: "MechMath Agent Team"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/MechMath/MechMath-agent-team"
category: "ai-programs/agents/math-agents"
tags: ["ai-for-math", "math-agent", "lean4", "proof-generation", "knowledge-base"]
primary_language: "Python"
license: "NOASSERTION"
stars: 11
forks: 2
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API + pinned source and docs review only"
docker_support: false
gpu_required: false
estimated_cpu: "无实测"
estimated_memory: "无实测"
estimated_storage: "无实测"
status: active
ratings:
  capability: 4
  usability: 3
  performance: 3
  code_quality: 3
  documentation: 4
  community: 2
  maturity: 2
  extensibility: 3
  security: 2
  recommendation: 3
overall_score: 2.9
sources:
  - "[GH:meta] https://api.github.com/repos/MechMath/MechMath-agent-team 2026-12-27 GitHub REST 快照，未归档，默认分支 main，Python，11 stars、2 forks、0 open issues（含 PR），issues/PR 查询均空，contributors 返回 1 人，license=null。main 最新提交为 3ca66519b5892e95a89ab7426006a42a4253d7e4（2026-09-11 UTC）。"
  - "[GH:release] https://github.com/MechMath/MechMath-agent-team/releases/tag/v0.1.0 GitHub Releases 查询返回这一个版本，发布于 2026-09-11，无额外发布资产。"
  - "[GH:readme] https://github.com/MechMath/MechMath-agent-team/blob/3ca66519b5892e95a89ab7426006a42a4253d7e4/README.md#L1-L377 三个组件与共享数据，安装、启动、自然语言探索/核证、Lean 门禁及研究人员职责。"
  - "[GH:nl] https://github.com/MechMath/MechMath-agent-team/tree/3ca66519b5892e95a89ab7426006a42a4253d7e4/nl-prover 核对 README.md、cli_tools/_gate/discovery.py 及 cli_tools/_verify/dispatch.py。含双 CLI 入口、文件交接、探索检查和冷启动审阅派发。"
  - "[GH:fl-kb] 同提交 https://github.com/MechMath/MechMath-agent-team/blob/3ca66519b5892e95a89ab7426006a42a4253d7e4/fl-prover/README.md#L1-L62 含四项机械门禁和两项命题审读，cli_tools/_lean/verdict.py 判读构建记录。kb-manager/README.md 记录来源登记、入库和 Markdown 知识卡查询。"
  - "[GH:launch] https://github.com/MechMath/MechMath-agent-team/tree/3ca66519b5892e95a89ab7426006a42a4253d7e4 根与组件 pyproject.toml、uv.lock、start.sh 和 init.sh。根要求 Python 3.14，两个 prover 单独要求 3.12+，启动器按角色挂接额外数据目录，初始化确认后重置副本 Git 历史。"
  - "[GH:tree] https://api.github.com/repos/MechMath/MechMath-agent-team/git/trees/3ca66519b5892e95a89ab7426006a42a4253d7e4?recursive=1 固定提交递归树未截断，根与三个组件等所有嵌套路径未见 LICENSE、COPYING、NOTICE 等许可文件，四份 pyproject.toml 和根/组件 README 未声明仓库许可。见两个 prover 的门禁测试文件，未见 GitHub Actions 工作流、Dockerfile 或 Compose。"
  - "[GH:security] https://api.github.com/repos/MechMath/MechMath-agent-team/security-advisories 2026-12-27 返回 []。固定提交 nl-prover/cli_tools/_external/cross.py L68–105 会读取选定的证明、题目和引理文件并向选定模型服务发送内容。"
  - "[WikiLocal:comparisons] 本地同目录 danus.md、archon.md 的定位段，分别覆盖自然语言证明审阅与 Lean 项目形式化。"
---

# MechMath Agent Team

> 在共享研究目录中组织自然语言证明、Lean 4 形式化与知识归档的多智能体项目模板。
>
> **状态**: `active` · **总分**: 2.9/5 · **推荐度**: 3/5

## 一句话总结
面向会审读自然语言证明、能管理 Lean 项目的研究者，把探索路线、待证命题、形式化结果和参考资料保存在同一项目中 [GH:readme]。

## 总体评价
公开仓库将 MechMath 研究计划的 NL-Prover、FL-Prover、KB-Manager 三个组件打包为项目模板，经 `data/` 交接。本次只核对固定提交和 GitHub 元数据，未运行模型或 Lean，研究案例无法据此外推成功率、成本或自治程度 [GH:readme][GH:tree]。

## 推荐度：3/5
面向愿意逐项复核、已有 Lean 工具链并能隔离模型凭据的 AI4Math 研究者，值得研读。试用、修改或分发前应确认授权，当前仓库许可未明 [GH:readme][GH:meta][GH:tree]。

## 优势
1. 将探索与核证拆成不同阶段。待核结论、失败路线和审阅记录可以留给下一轮 [GH:readme][GH:nl]。
2. Lean 路径记录构建判定与待证依赖，同时安排命题语义复核 [GH:fl-kb]。

## 劣势
1. 三个组件有独立入口，研究人员需要在会话间切换并理解文件交接规则 [GH:readme][GH:launch]。
2. 默认分支可见自动化测试源码，但没有可核实的 GitHub Actions 工作流，许可也未明确 [GH:tree]。

---

## 适合什么场景
用同一研究目录维护参考资料、问题分解和论证草稿，再把选定命题交给 Lean 项目形式化。也适合拆读审阅与知识沉淀流程 [GH:readme][GH:fl-kb]。

## 不适合什么场景
直接将自然语言审阅结果当成形式证明，或把敏感材料、生产凭据和未隔离工作目录交给模型会话 [GH:readme][GH:launch][GH:security]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|------|------|-----------|
| Danus | 冷启动 LLM verifier 与事实图 | 对应 NL-Prover 的自然语言核证侧，侧重将审阅通过的事实写入带依赖的图 [WikiLocal:comparisons] |
| Archon | Lean 4 仓库级形式化 | 对应 FL-Prover，围绕 Lean 仓库的蓝图、依赖和构建组织长程任务 [WikiLocal:comparisons] |

依据同目录既有条目比较工作流定位，本轮未按同一评分框架重审对照项目 [WikiLocal:comparisons]。

---

## 它能做什么
能力 4/5。NL-Prover 检索文献、拆引理、探索反例并让新的 LLM 会话审读证明稿。KB-Manager 由 Codex 驱动，登记来源、编制知识卡并负责归档。FL-Prover 检查 Lean 编译、占位符、允许的公理与受保护命题是否改动。Lean 内核检查编码后的命题，源命题的语义对应仍由模型审读和研究人员复核 [GH:readme][GH:nl][GH:fl-kb]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|------|-----|------|------|------|
| 自然语言证明或知识库 | 无实测 | 无实测 | 无实测 | 根工作区用 Python 3.14、uv、Git 和 Codex。NL-Prover 可选 Claude Code |
| Lean 形式化 | 无实测 | 无实测 | 无实测 | 另需 elan、Lake 和匹配的 Lean 4 工具链。可选 Claude Code |

资源效率 3/5，按静态证据暂评。启动路径以 shell 为基础，未核验跨平台行为。未查到官方发布的 Docker 镜像，常规用法无本地 GPU 要求。多轮模型调用的费用和 Lean 构建开销随任务而变，暂无可比较实测 [GH:readme][GH:launch][GH:tree]。

## 上手体验
3/5。根 README 给出统一启动流程，仍需配好 CLI 登录和相应工具链。模板初始化脚本在确认后删除副本的根 `.git` 且不备份，适用于独立项目副本 [GH:readme][GH:launch]。

## 代码质量
3/5。CLI 门面与底层门禁分开，冷启动评审派发、探索检查和 Lean 构建判定能在源码追踪。树内有若干门禁测试，本次未执行 [GH:nl][GH:fl-kb][GH:tree]。

## 可扩展性
3/5。两种 prover 复用角色提示词与工具，文件约定与 CLI 提供扩展点。新增深层行为要同步审视调度、提示词和门禁约定 [GH:nl][GH:fl-kb]。

## 文档质量
4/5。根 README 包含安装、权限、共享数据和代表性流程，各组件细化角色与工具或知识卡规范。跨平台兼容性和运行成本缺少验证资料 [GH:readme][GH:nl][GH:fl-kb]。

## 社区与成熟度
| 维度 | 评分 | 依据 |
|------|------|------|
| 社区活跃度 | 2/5 | 贡献者接口可见 1 人，未查到 issues 或 PR 互动 [GH:meta] |
| 成熟度 | 2/5 | 2026-09-11 更新 main 并发布 `v0.1.0`，尚缺多版本兼容性和长期使用证据 [GH:meta][GH:release] |

## 安全与风险
2/5。启动器按角色挂接目录，仍须检查实际 CLI 权限。启用外部核查可能传出证明材料。此次仓库 GHSA 查询未发现已发布公告，依赖未审计。递归树与文档未找到仓库许可，`NOASSERTION` 表示授权范围未确认，GitHub API 实际返回 `license=null` [GH:launch][GH:security][GH:tree][GH:meta]。

## 学习价值
适合研读冷启动审阅、Lean 构建证据和人类语义复核如何各自记录，也可参考失败路线经知识卡交接给后续研究的设计 [GH:nl][GH:fl-kb][GH:readme]。
