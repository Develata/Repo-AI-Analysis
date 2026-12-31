---
title: "Rethlas-OSV"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/OSVerify/Rethlas-OSV"
category: "ai-programs/agents/math-agents"
tags: ["ai-for-math", "math-agent", "proof-generation", "llm-verifier", "codex", "desktop"]
primary_language: "Python"
license: "Apache-2.0"
stars: 13
forks: 2
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API、固定提交的文档、源码及构建配置静态检查。未启动应用、调用模型、校验安装包或复验上游样例。"
docker_support: false
gpu_required: false
estimated_cpu: "未公布或实测"
estimated_memory: "未公布或实测"
estimated_storage: "安装后占用未测，归档大小见发布资料"
status: active
ratings:
  capability: 3
  usability: 3
  performance: 3
  code_quality: 4
  documentation: 4
  community: 2
  maturity: 2
  extensibility: 3
  security: 2
  recommendation: 3
overall_score: 2.9
sources:
  - "[GH:api] https://api.github.com/repos/OSVerify/Rethlas-OSV，2026-12-27 REST 快照。main、Python、archived=false、disabled=false、fork=false、Apache-2.0，13 stars、2 forks、0 个开放 issue/PR，贡献者接口返回 2 人。2026-10-13 建仓，main 末次提交 2026-10-25。"
  - "[GH:release] https://github.com/OSVerify/Rethlas-OSV/releases/tag/v1.1.1，GitHub Releases API 分页核验，7 个非预发布 Release 均在 2026-10，最新 v1.1.1 于 10-25 发布。该版附 macOS ARM64/Intel DMG、Linux x86-64 tar.gz 与 SHA256SUMS.txt，三个安装归档在 209316269 到 229982488 字节之间，发布说明标注 macOS 未签名。未下载或校验。"
  - "[GH:readme] https://github.com/OSVerify/Rethlas-OSV/blob/8b906d37e2a0a351e0b9182c66b982fde45da69c/README.md 第 3–79 行。Codex 登录、源码依赖、未经 Apple Developer ID 签名、GUI、草稿循环、人审含义及生成器可读审阅记录的限制。"
  - "[GH:guide] https://github.com/OSVerify/Rethlas-OSV/blob/8b906d37e2a0a351e0b9182c66b982fde45da69c/docs/guide.md，GUI、配置、部分/完整审查、分支、反馈、人审交接与续跑。第 319–358 行覆盖逐轮审查和超时。"
  - "[GH:runner] https://github.com/OSVerify/Rethlas-OSV/blob/8b906d37e2a0a351e0b9182c66b982fde45da69c/src/rethlas_osv/runner.py 第 263 行按 candidate_ready 路由 partial/full_solution，第 344–370 行保存人审交接。"
  - "[GH:lineage] https://github.com/OSVerify/Rethlas-OSV/tree/8b906d37e2a0a351e0b9182c66b982fde45da69c。LICENSE、NOTICE.md 与 src/rethlas_osv/vendor/UPSTREAM.json 保留 Apache-2.0 归属及 Rethlas 上游提交 887cc46427636bbdd235160a112f9a30ae81d040。docs/rethlas-adaptation.md 记录原 HTTP 验证器和 shell 循环被替换，仍有旧版仅审完整解的描述。"
  - "[GH:tree] https://github.com/OSVerify/Rethlas-OSV/tree/8b906d37e2a0a351e0b9182c66b982fde45da69c。pyproject.toml 有 CLI/GUI 入口，uv 锁定 OSVerify v0.7.1。tests 含编排和 GUI 测试，ci.yml 配置 Ubuntu 的 Ruff/pytest，desktop-apps.yml 负责打包与清单。packaging/macos/README.md 说明无批准的签名身份时使用 ad-hoc 签名。完整树未见 Docker 配置。"
  - "[GH:checks] https://api.github.com/repos/OSVerify/Rethlas-OSV/commits/8b906d37e2a0a351e0b9182c66b982fde45da69c/check-runs，test、两个 macOS 构建、Linux 构建和 release 检查结论均为 success。"
  - "[GH:osverify] https://github.com/OSVerify/OSVerify/blob/c43385bcbedec943cabe0d7e95df5b50404d9acb/README.md，v0.7.1。说明候选错误由模型提议与核查，独立审计角色逐字批准可发布反馈，通过后仍需专家确认。"
  - "[GH:smoke] https://github.com/OSVerify/Rethlas-OSV/blob/8b906d37e2a0a351e0b9182c66b982fde45da69c/docs/rethlas-smoke-test.md，上游于 2026-09-13 用预发布组件做已知定理的传输与集成检查。"
  - "[GH:advisories] https://api.github.com/repos/OSVerify/Rethlas-OSV/security-advisories，2026-12-27 返回 []。"
  - "[WikiLocal:comparisons] 本地同目录 rethlas.md 与 archon.md。对照原生成复核原型和 Lean 4 形式化工作流的定位。"
---

# Rethlas-OSV

> 用 OSVerify 审查 Rethlas 生成的证明草稿，再将通过筛查的完整稿交给人复核。
>
> **状态**: `active` · **总分**: 2.9/5 · **推荐度**: 3/5
> **验证边界**仅静态核查。桌面包、模型调用、运行资源和数学表现均未复验。

## 一句话总结
面向要给自然语言证明草稿做多轮筛查的研究者，提供 CLI、桌面端和本地 Web GUI。最终是否接受由人判断 [GH:readme][GH:guide]。

## 总体评价
项目固定引入 `frenzymath/Rethlas` 的生成侧，另写 Python 编排并接入 OSVerify。GitHub 标记 `fork=false`，仓库独立发布软件和桌面包。保留的上游代码、归属和固定提交见 `NOTICE.md` 与源码清单 [GH:api][GH:release][GH:lineage]。

## 推荐度：3/5
适合能自行审读证明、愿意在隔离工作区试用 Codex 的研究者。macOS 包未用 Apple Developer ID 签名，应先核验发行来源并评估本机安装策略 [GH:readme][GH:release]。

## 优势
1. 编排器冻结待审草稿，只将审计角色逐字批准的反馈交回生成器，保留可复核的交接记录 [GH:guide][GH:runner][GH:osverify]。
2. 有并行候选、多轮修订和断点续跑，桌面端与 Web GUI 也可单独审查解答和论文 [GH:readme][GH:guide]。

## 劣势
1. 模型审查侧重筛出可核验的错误。生成和审查默认用同一模型，仍可能漏掉相同的错误。通过筛查只触发人工复核，形式化证明需要另用 Lean 检查 [GH:readme][GH:guide][GH:osverify]。
2. 生成端的读隔离靠指令，能读取账户可读的审阅记录。Windows 未受支持 [GH:readme]。

## 适合什么场景
对允许送入 Codex 的研究材料试做候选证明筛查，或用 GUI 审读单份解答与论文 [GH:readme][GH:guide]。

## 不适合什么场景
自动认证定理、要求 Lean 证书、处理不得送入外部模型的资料，或在需要开发者签名的 macOS 环境直接部署 [GH:readme][GH:release]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Rethlas | 自然语言证明生成与 LLM 复核原型 | 提供被引入的生成侧。Rethlas-OSV 另用 OSVerify 的审计反馈、人工交接和独立桌面交付 |
| Archon | Lean 4 项目级形式化 | 面向可由 Lean 检查的形式化产物，本项目将自然语言候选交给专家复核 |

同属 `ai-programs/agents/math-agents`，仅依据既有条目比较定位，未按同一 10 维度重审 [WikiLocal:comparisons][GH:lineage][GH:guide][GH:release]。

## 它能做什么
评分 3/5。生成回合结束后按草稿状态进入部分进展或完整证明审查。仅完整证明取得 `READY_FOR_HUMAN` 才交接审过的版本，部分通过后继续生成。上游已知定理样例只覆盖传输与集成 [GH:guide][GH:runner][GH:smoke]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 桌面端或源码运行 | 未公布或实测 | 未公布或实测 | v1.1.1 安装归档约 209–230 MB | 解包后占用未测，模型额度和日志随分支、轮次与重试而变 [GH:release][GH:guide] |

资源效率 3/5 为保守分。桌面包覆盖 macOS ARM64/Intel 与 Linux x86-64。源码要求 Python 3.12+、uv 和 Codex CLI 0.162+，需自有 Codex 账户。文档所述用法无本地 GPU 硬性要求，未见官方 Docker 交付 [GH:readme][GH:tree]。

## 上手体验
评分 3/5。桌面包和 GUI 让读者可从文件开始试用，仍需登录 Codex 并理解用量、审查状态和续跑。macOS 首次启动会遇到系统校验阻拦 [GH:readme][GH:guide][GH:release]。

## 代码质量
评分 4/5。生成、编排、GUI 分开组织，有锁文件和测试。GitHub 记录所查提交的测试和打包检查成功，覆盖率与实际运行表现未复验 [GH:tree][GH:runner][GH:checks]。

## 可扩展性
评分 3/5。可分别选择生成和审查模型，调整分支与并发。仓库提供可修改的 Python 模块和生成技能，未见稳定第三方插件接口 [GH:guide][GH:tree][GH:lineage]。

## 文档质量
评分 4/5。README 和指南覆盖安装、状态、预算与续跑。旧适配说明仍写只审完整解，当前行为以指南和分流代码为准 [GH:readme][GH:guide][GH:lineage][GH:runner]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 贡献者接口有 2 人，暂无开放 issue 或 PR 可用于判断响应 [GH:api] |
| 成熟度 | 2/5 | 10 月内发了 7 个非预发布版本，桌面交付仍定位 beta。对审查实现的变更，上游要求新建运行目录，历史冻结的运行记录不迁移 [GH:api][GH:release][GH:guide] |

## 安全与风险
评分 2/5。账户级可读文件与模型执行是实际信任边界，敏感研究目录与凭据须隔离。发行清单提供完整性核对，macOS 包仍缺 Apple Developer ID 签名。本次未发现已发布的仓库 GHSA，依赖和二进制未审计 [GH:readme][GH:release][GH:tree][GH:advisories]。

## 学习价值
可用来研究如何冻结候选稿、限制反馈内容，并把模型筛查和人工签收做成可审计的交接 [GH:guide][GH:runner]。
