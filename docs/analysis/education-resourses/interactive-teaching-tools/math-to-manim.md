---
title: "Math-To-Manim"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/HarleyCoops/Math-To-Manim"
category: "education-resourses/interactive-teaching-tools"
tags: ["math-visualization", "teaching-content", "llm-code-generation"]
previous_repo: ""
successor: ""
primary_language: "Python"
license: "MIT"
stars: 3433
forks: 392
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照与固定提交树、源码、文档静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未测，随段落、渲染画质和编码并行数变化"
estimated_memory: "未测，随并行数、几何对象和帧尺寸变化"
estimated_storage: "未测，运行目录保留代码、尝试、日志、样帧和 MP4"
status: active
ratings:
  capability: 4
  usability: 2
  performance: 3
  code_quality: 3
  documentation: 4
  community: 3
  maturity: 2
  extensibility: 4
  security: 2
  recommendation: 3
overall_score: 3.0
sources:
  - "[GH:meta] https://api.github.com/repos/HarleyCoops/Math-To-Manim · 2026-12-27 快照。公开、未归档、Python、MIT、3433 stars、392 forks，open_issues_count 为 3。固定 main 提交 f731e3b82235fcd8d08ca0634231352e8e8887f6，2026-12-25。"
  - "[GH:readme] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/README.md · 示例影片索引和 Mythos 快速入门，含 Claude 授权、工具链、输入 brief、运行目录与恢复说明。媒体内容未读取。"
  - "[GH:manifest] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/pyproject.toml · 包版本 2.1.0，Python 3.10+，默认 math-to-manim 与 m2m 指向 Astra。astra extra 固定 Manim 0.19 系列，studio extra 固定 Manim 0.22 系列并含 Claude Agent SDK。"
  - "[GH:astra] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/docs/ASTRA_PIPELINE.md · 六个规划阶段、逐幕编排、Codex SDK 登录、并发、预算、恢复、单场景路径和 render-existing。对照同提交 src/astra/cli.py、bridge.mjs 和 film/production.py。"
  - "[GH:bundle] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/docs/ASTRA_BUNDLE.md · 安装、Node 18+ 与 npm、Manim 原生依赖、FFmpeg、TeX。文档示例 wheel 为 2.0.0，依赖与命令须以所选发行物核对。"
  - "[GH:mythos] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/docs/MYTHOS_PIPELINE.md · 无工具的六阶段规划、逐幕代码、SDK 工具权限、稿件检查、替代幕和中断恢复。对照同提交 src/mythos/act_agent.py、scene_checks.py、film_render.py、render.py。"
  - "[GH:checks] https://github.com/HarleyCoops/Math-To-Manim/tree/f731e3b82235fcd8d08ca0634231352e8e8887f6/src/astra · film/production.py 169–227 行和 film/film_render.py 的成片规格、拼接前后帧数、抽帧与清单。rendering.py 的单场景源码 AST、静帧探针、MP4 和媒体元数据检查。pipeline.py 的抽帧证据与审查状态。"
  - "[GH:jev] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/docs/JEV.md · 默认建议审查、显式 gated 模式、TypeSafe 独立凭据、采样限制、Astra 看图与 Jev 文本判断的分工。"
  - "[GH:companions] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/docs/MYTHOS_COMPANIONS.md · 可选 TeX、Lean 伴随稿，静态检查、按工具链编译和 skipped 状态。"
  - "[GH:mcp] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/src/astra/mcp_server.py · 创建任务、读取状态、列出运行与读取场景，支持 stdio 和回环 HTTP。"
  - "[GH:ci] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/.github/workflows/ci.yml · pytest、无模型冒烟、MCP 注册与渲染集成测试配置。未核对运行结果。"
  - "[GH:security] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/docs/security.md · 记录 Mythos 与 Sol 渲染路径、子进程约束与剩余的 Python 执行权限。另见同提交 AGENTS.md 与 src/astra/environment.py 的 Astra 执行边界。"
  - "[GH:compose] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/deployment/docker-compose.base44.yml · Base44 开发服务使用通用 python:3.12-slim，影片生产独立运行。仓库另含 environments/ 下用途各异的 Dockerfile。"
  - "[GH:license] https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/LICENSE · 顶层 MIT。papers/pi-approximations/source/LICENSE 与 papers/transcendence-382/LICENSE-openai-math 为 Apache-2.0 文本，第三方素材需分别核查。"
  - "[GH:activity] https://github.com/HarleyCoops/Math-To-Manim/releases · 2026-12-27 Release 样本为 errors-that-cancel-film-2026-12-22、shape-of-intelligence-intellect4-film-2026-12-21 和 universe-held-up-almost-nothing-film-2026-12-21，皆为影片发布。开放样本含影片 PR https://github.com/HarleyCoops/Math-To-Manim/pull/137 、https://github.com/HarleyCoops/Math-To-Manim/pull/131 和 CI 配置检查 PR https://github.com/HarleyCoops/Math-To-Manim/pull/112 。"
  - "[GH:advisories] https://github.com/HarleyCoops/Math-To-Manim/security/advisories · 2026-12-27 仓库 Security Advisories API 样本为空数组。"
  - "[GH:peers] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/README.md 与 https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/README.md · 仅供程序化渲染器与学员操作型课程的定位对比。"
---

# Math-To-Manim

> 用模型规划数学讲解、编写 Manim 场景，并保留影片和各阶段的审核材料。
>
> **状态**: `active` · **总分** 3.0/5 · **推荐度** 3/5 · 固定提交静态审阅

## 一句话总结

由讲解提纲生成数学动画。

## 总体评价

默认 `math-to-manim` 命令走 Astra，README 的快速入门走 Mythos。两条路径都将讲解规划和场景编写拆成阶段，经本地工具链生成影片。作者通过 brief、预算、源码和恢复选项控制制作。交付主要供观看与再编辑，证据集中于内容创作。本次只读固定提交和元数据，模型、代码、构建和媒体质量均未实测 [GH:manifest][GH:readme][GH:astra][GH:mythos]。

## 推荐度：3/5

熟悉 Manim、能审查 Python 且可将已公开材料提交给所选模型服务的教师或制作者，可先用一个短场景试做。选定单一路径，固定依赖，审阅模型产物后在隔离环境渲染，再逐项核对讲稿、公式与镜头 [GH:manifest][GH:astra][GH:security]。

## 优势

1. 规划、场景、分幕结果和运行清单可分开检查。符合条件的计划与片段可复用，作者能定位失败发生在哪一幕 [GH:astra][GH:mythos]。
2. 源码检查、实际渲染、抽帧和审查记录形成多种证据。Astra 支持只生成源码，也可从已有场景完成无模型调用的本地渲染 [GH:astra][GH:checks][GH:jev]。

## 劣势

1. 默认命令和快速入门对应不同模型、登录和 Manim 版本区间。照搬其他路径的环境、命令或证据字段容易出错 [GH:manifest][GH:readme][GH:bundle]。
2. 多轮生成、修补和分段渲染会放大处理时间。Mythos 可将未通过的幕标为 `fallback` 后交付，是否接受该段由作者检查 [GH:readme][GH:mythos]。

## 适合什么场景

- 将公开数学稿件或既有讲义改编为可人工校订的动画素材。先确认定义、前置概念、出处和叙述范围，再检查分镜与画面 [GH:readme][GH:astra][GH:mythos]。

## 不适合什么场景

- 用作按学生答题实时更新策略的导师、无人核签的论文结论发布、全片数学正确性认证，或处理无法交给模型的未公开手稿 [GH:readme][GH:astra][GH:jev][GH:companions]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Manim | Python 场景动画渲染器 | Manim 执行作者提供的场景。Math-To-Manim 在上游加入模型规划、场景生成与审查记录 [GH:peers][GH:astra] |
| ohmwork | 浏览器电子课与参数实验 | ohmwork 由学员操作课页控件。Math-To-Manim 的控制项集中在作者的制作流程和影片交付 [GH:peers][GH:mythos] |

在 `education-resourses/interactive-teaching-tools` 范围内比较相邻工作环节。比较表仅说明定位，未作同口径的十维对照测试 [GH:peers]。

## 它能做什么

能力 4/5。Astra 默认分幕流程先确定目标受众与结论，再组织前置概念、章节节奏、公式、镜头与场景规格。Codex SDK 会话返回场景代码，由编排程序执行静态检查、渲染草稿、提供抽样帧供修订，再拼接成片。Mythos 的六个规划阶段按约束返回 JSON。逐幕编码会话使用限定的文件读取、写入和编辑工具，以及草渲染和抽帧两个 MCP 工具。运行目录保留阶段文件、代码和状态，恢复时复用符合条件的产物 [GH:astra][GH:mythos][GH:checks]。

检查范围可分三层。源码层检查 Python、场景与幕的结构，并按路径检查部分 TeX 写法和编译。执行层检查草稿或静帧能否产出，并按路径核对成片尺寸、帧率、时长或拼接帧数。视觉层让模型查看抽样帧，适合发现可见的遮挡、符号或文字问题。Astra 看图，TypeSafe Jev 对整理成文字的证据作判断。默认 Jev 给建议，显式启用 `gated` 后才按审查结论阻止交付。公式语义、动画全程与论文论证仍需各自核验。可选 Lean 伴随稿仅在另配 Lake 与 Mathlib 时构建，构建结果的范围是提交给 Lean 的文件 [GH:checks][GH:mythos][GH:jev][GH:companions]。

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 默认 Astra 路径 | 未测 | 未测 | 未测 | 文档列 Python 3.10+、Node 18+、npm 与 Codex ChatGPT 登录。制片需补齐 Manim 原生库、FFmpeg 和 TeX，调用 Jev 另需 TypeSafe 凭据 [GH:manifest][GH:bundle][GH:astra][GH:jev] |
| README 的 Mythos 路径 | 未测 | 未测 | 未测 | 文档列 Python 3.11+、Node 18+、Claude Code 与具备 Fable 5.2 的订阅、Manim、FFmpeg/ffprobe、TeX/dvisvgm。macOS 另列 Cairo、Pango、pkg-config [GH:readme][GH:manifest] |

资源效率 3/5。可用并发、画质、分幕和恢复控制重复工作，模型时延、费用与本地资源均未测。上述 Manim 路径无明确本地 GPU 硬要求。Base44 Compose 用于开发服务，核心制片另行启动。`docker_support: false` 表示本次未核实官方预构建制片镜像 [GH:astra][GH:mythos][GH:readme][GH:compose]。

## 上手体验

2/5。Astra 与 Mythos 的入口、认证、Manim 依赖和恢复命令需要分别理解。`doctor` 可检查环境，操作者还能调预算与工人数、选审查模式，已有代码可单独渲染。多路径配置和原生工具链是初次上手的主要成本 [GH:readme][GH:astra][GH:bundle][GH:manifest]。

## 代码质量

3/5。作者阶段、场景检查、分段合成和清单各有实现，CI 配置了离线、集成和渲染冒烟检查。并存路径的审查和恢复语义需要分别维护，例如 Astra 分幕失败可使任务停在未完成，Mythos 允许带标记的替代幕。未执行测试或核对覆盖率 [GH:checks][GH:astra][GH:mythos][GH:ci]。

## 可扩展性

4/5。可编辑 brief、阶段材料和场景文件，可选择显式提供的多条模型路径。Astra 的 MCP 提供提交制作任务、读取运行清单与场景代码的接口，可接入外部制作流程。深度修改各模型调度仍涉及各自实现 [GH:astra][GH:manifest][GH:mcp]。

## 文档质量

4/5。流水线、审查模式、失败恢复和伴随稿各有文档。不同入口的运行方式需要交叉核对，Astra bundle 文档中的示例包版本与当前构建清单版本不同 [GH:readme][GH:astra][GH:mythos][GH:jev][GH:companions][GH:bundle][GH:manifest]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 3/5 | 2026-12-27 快照为 3433 stars、392 forks。开放样本含影片与 CI 配置 PR，处理速度和贡献者构成未核实 [GH:meta][GH:activity] |
| 成熟度 | 2/5 | 当前清单标 2.1.0，最近采到的 GitHub Release 都是影片交付。多入口和依赖区间仍需逐条固定，通用安装物与长期兼容承诺证据不足 [GH:manifest][GH:activity][GH:bundle] |

## 安全与风险

2/5。模型收到 brief 与选定材料，部分审查还会收到采样图或整理后的证据。运行目录保存生成代码与过程记录，应按所含材料管理。场景 Python 在本地由 Manim 执行，源码筛查、子进程参数与环境变量过滤的覆盖有限，运行权限仍取决于宿主隔离。顶层代码为 MIT，仓库含单独的 Apache-2.0 论文素材许可文本，素材及发布权利需逐项核对。本次快照查询未见已发布仓库 GHSA，依赖安全未审计 [GH:astra][GH:mythos][GH:jev][GH:security][GH:license][GH:advisories]。

## 学习价值

可沿 brief、数学说明、镜头规格、场景代码和分段影片追查一条公式怎样进入画面。用清单、抽样帧和有条件的伴随构建，练习分别记录制片证据与论证核查结果 [GH:astra][GH:mythos][GH:checks][GH:companions]。
