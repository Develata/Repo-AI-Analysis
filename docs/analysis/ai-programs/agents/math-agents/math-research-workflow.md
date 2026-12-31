---
title: "math-research-workflow"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/pandaycxie/math-research-workflow"
category: "ai-programs/agents/math-agents"
tags: ["ai-for-math", "math-agent", "codex", "agent-skills", "proof-refactoring", "latex"]
primary_language: "Python"
license: "NOASSERTION"
stars: 2
forks: 0
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API、固定提交的完整文件树、文档与辅助脚本静态检查。未安装、运行或复现实验。"
docker_support: false
gpu_required: false
estimated_cpu: "未公布或实测"
estimated_memory: "未公布或实测"
estimated_storage: "未公布或实测，取决于研究产物"
status: active
ratings:
  capability: 3
  usability: 3
  performance: 3
  code_quality: 3
  documentation: 4
  community: 2
  maturity: 2
  extensibility: 2
  security: 3
  recommendation: 3
overall_score: 2.8
sources:
  - "[GH:api] https://api.github.com/repos/pandaycxie/math-research-workflow，2026-12-27 REST 快照。main、Python、archived=false、disabled=false、license=null，2 stars、0 forks、0 个开放 issue/PR。2026-08-27 建仓，main 末次提交 2026-08-28。releases 和 issues 结果为空，pulls 返回同一作者的 4 个已合并 PR，contributors 返回 1 人。固定提交的 /license 接口返回 HTTP 404。"
  - "[GH:tree] https://github.com/pandaycxie/math-research-workflow/tree/bf26d8bce4d2bea2738d25a8c1736a31e61613fe，完整树共 23 个文件。三个技能各有 Python 辅助脚本和 unittest 测试文件，未见许可证文件、包清单、Actions 工作流或 Docker 配置。三个脚本未见授权声明。"
  - "[GH:readme] https://github.com/pandaycxie/math-research-workflow/blob/bf26d8bce4d2bea2738d25a8c1736a31e61613fe/README.md 第 9–87 行及同提交 README.zh-CN.md。声明本地技能安装、标准库辅助脚本、测试、信任边界和实验状态。两份 README 均未声明许可证。"
  - "[GH:skills] https://github.com/pandaycxie/math-research-workflow/tree/bf26d8bce4d2bea2738d25a8c1736a31e61613fe/skills。三个 SKILL.md 及 research-loop/references/completion.md 规定图状态、恢复检查、证明重构及显式下游授权。脚本分别检查研究图、重构交接和文稿文件。"
  - "[GH:advisories] https://api.github.com/repos/pandaycxie/math-research-workflow/security-advisories，2026-12-27 返回 []。"
  - "[WikiLocal:comparisons] 本地同目录 iteris.md 与 rethlas.md。对照计算数学工作区、自然语言证明生成复核循环的定位。"
---

# math-research-workflow

> 把数学研究记录、证明重构和 LaTeX 写作连起来的三项 Codex 技能。
>
> **状态**: `active` · **总分**: 2.8/5 · **推荐度**: 3/5
> **验证边界**仅静态核查。安装、测试、模型流程及文稿构建均未执行。

## 一句话总结
适合想让长期数学研究可续接、关键结论可回查的 Codex 用户。复用前需向作者确认授权 [GH:readme][GH:tree][GH:api]。

## 总体评价
项目把定理记录、必要依赖和探索日志保存在项目内，再按用户批准进入重构或写稿。模型协助推进，脚本检查记录和文件，研究者负责论证与最终验收。`active` 表示仓库未归档，工具仍标为实验性 [GH:skills][GH:readme][GH:api]。

## 推荐度：3/5
适合已有 Codex、能独立复核证明的数学研究者参考其记录与交接设计。团队复制、改编与分发前应先取得明确授权 [GH:skills][GH:readme][GH:tree][GH:api]。

## 优势
1. 按命题记录范围、证据和必要依赖，失败路线另入日志，恢复时可以按当前目标查阅 [GH:skills]。
2. 重构只读上游材料，文稿交接绑定源文件摘要，发现核心缺口可回到研究阶段 [GH:skills]。

## 劣势
1. 下游技能依赖具体文件约定与当前交接状态，实验期接口和格式可能变化 [GH:readme][GH:skills]。
2. 规则由宿主模型执行，验证器覆盖结构和文件完整性，数学论证、引文与稿件仍须复核 [GH:readme]。

## 适合什么场景
长期课题的断点恢复、关键引理及证据追踪、完成证明后的定稿交接 [GH:skills]。

## 不适合什么场景
要求 Lean 内核证书、无人值守验收或已有明确授权要求的团队直接导入 [GH:readme][GH:tree][GH:api]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Iteris | 计算数学研究工作区 | 围绕实验、任务和报告组织研究，本项目围绕命题依赖和写作交接组织技能 |
| Rethlas | 自然语言证明生成与模型复核 | 围绕候选证明修订，本项目覆盖长期研究记录及完成后的重构与成稿 |

同属 `ai-programs/agents/math-agents`，仅依据既有条目比较定位，未按同一 10 维度重审 [WikiLocal:comparisons]。

## 它能做什么
评分 3/5。`research-loop` 维护 `KEY_RESULTS.md`、`KEY_RESULTS.graph.json` 和 `RESEARCH_LOG.md`，用审阅摘要跟踪目标依赖与证据是否改动。`proof-refactor` 把已完成的证明依赖整理成精简证明和派生图。`proof-to-paper` 从完成的证明材料起草 LaTeX。后两步需分别获得用户明确批准 [GH:skills]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| Codex 研究工作区 | 未公布或实测 | 未公布或实测 | 随证据与文稿增长 | 辅助脚本用 Python 3 标准库，端到端用量取决于会话和外部工具 [GH:readme] |

资源效率 3/5 是缺少实测时的保守分。按 Codex 技能目录使用，平台兼容性未测试，未见官方 Docker 交付。文档所述用法无本地 GPU 硬性要求，运行计算实验或构建文稿时再按任务准备工具链 [GH:readme][GH:tree][GH:skills]。

## 上手体验
评分 3/5。文档给出项目级或用户级安装及无覆盖初始化。首次使用还要理解状态、依赖和下游交接条件 [GH:readme][GH:skills]。

## 代码质量
评分 3/5。技能分目录维护，辅助脚本各有 unittest 测试文件。完整树未见 Actions 工作流，本次未执行测试 [GH:tree][GH:readme]。

## 可扩展性
评分 2/5。三个技能可按需选取，下游仍依赖约定的图与交接格式。未见稳定扩展接口，改编授权也未明确 [GH:skills][GH:tree][GH:api]。

## 文档质量
评分 4/5。中英文 README 覆盖流程、上手和信任边界，各技能有细化规则。接口仍标为实验性，缺少版本化迁移说明 [GH:readme][GH:skills][GH:tree]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 贡献者接口返回 1 人，4 个已合并 PR 均来自该作者，公开协作样本有限 [GH:api] |
| 成熟度 | 2/5 | 8 月 28 日后 main 未见更新，无 GitHub Release，README 明示格式可能变动 [GH:api][GH:readme] |

## 安全与风险
评分 3/5。脚本可检查依赖环、证据路径与摘要，仍应核查模型读取研究资料的权限和复现命令。GitHub 许可字段为 `null`，所查树、README 和三个脚本均缺少明确授权证据。本次未发现已发布的仓库 GHSA，依赖与宿主运行风险未审计 [GH:readme][GH:tree][GH:api][GH:advisories]。

## 学习价值
值得借鉴的设计是保持论证来源可追溯，并将新数学缺口退回研究阶段，避免在重写时丢失假设或证据 [GH:skills]。
