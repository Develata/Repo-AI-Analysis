---
title: "ohmwork"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/linjiejim/ohmwork"
category: "education-resourses/interactive-teaching-tools"
tags: ["electronics", "interactive-learning", "circuit-schematics"]
previous_repo: ""
successor: ""
primary_language: "TypeScript"
license: "MIT"
stars: 1812
forks: 173
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照与固定提交树、源码、文档静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未测"
estimated_memory: "未测"
estimated_storage: "未测，源码构建与课程媒体占用待测"
status: active
ratings:
  capability: 3
  usability: 4
  performance: 3
  code_quality: 4
  documentation: 4
  community: 3
  maturity: 2
  extensibility: 3
  security: 3
  recommendation: 4
overall_score: 3.3
sources:
  - "[GH:meta] https://api.github.com/repos/linjiejim/ohmwork · 2026-12-27 快照。公开、未归档、TypeScript、MIT、1812 stars、173 forks，open_issues_count 为 0。仓库建于 2026-11-24。固定 main 提交 e0c4e432713b6b37bc264dd6bccaef478af72651，2026-12-25。"
  - "[GH:readme] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/README.md · 课程目录、双语入口、实验和测验、无密钥电路台、助教、原厂素材许可说明。"
  - "[GH:models] https://github.com/linjiejim/ohmwork/tree/e0c4e432713b6b37bc264dd6bccaef478af72651/src · src/lab/math.ts 的并联等效与串阻二极管二分求解。src/widgets 下 OhmsLawLab、SeriesParallelLab、RcFilterLab、DiodeCurveLab 的参数与读数实现。"
  - "[GH:circuit] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/docs/CIRCUIT.md · 电路台操作、描述语法、连线反查、内置库和仓库作者分别核对语法及电路可用性的抽样。"
  - "[GH:bench] https://github.com/linjiejim/ohmwork/tree/e0c4e432713b6b37bc264dd6bccaef478af72651/src/circuit · parse.ts、layout.ts、trace.ts、CircuitView.tsx、bench.ts、asking.ts 和 tutor-block.tsx 的检查、绘图、会话内状态、触发规则和延迟加载。另读同提交 src/site/BenchPage.tsx 的内置库选择与前后图切换。"
  - "[GH:dev] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/docs/DEVELOPMENT.md · 本地模式、课程文本构建、账号服务、模型数据流和构建选项。对照同提交 src/course.ts、vite.config.ts、package.json、package-lock.json、.github/workflows/deploy.yml。CI 配置用 Node 22、npm ci、Vitest、类型检查和构建，jim-learn 来自 v0.6.0 发布包。"
  - "[GH:authoring] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/docs/AUTHORING.md · 目录、MDX、组件、测验、双语和 3D 素材编写边界。"
  - "[GH:tests] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/src/tests/circuit.test.tsx · 源码中的解析、连线、布局、流向和接线展示测试，未执行。"
  - "[GH:reviewlesson] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/src/content/design/review-ai-circuit.mdx · 从 AI 电路到数据手册、功耗、瞬态与安全核查的课文。"
  - "[GH:license] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/LICENSE · 顶层 MIT。板卡素材分别见同提交 src/content/boards/ 下 arduino-uno.mdx、raspberry-pi-pico.mdx、esp32-devkitc.mdx 的来源说明。Uno 派生图与 3D 板按 CC BY-SA 4.0 发布，其他板卡按各自素材来源核查。"
  - "[GH:activity] https://github.com/linjiejim/ohmwork/releases/tag/v0.2.0 · 发布样本 v0.2.0，2026-11-30。近期合并的电路台与深入思考控制见 https://github.com/linjiejim/ohmwork/pull/39 及 https://github.com/linjiejim/ohmwork/pull/41 。"
  - "[GH:advisories] https://github.com/linjiejim/ohmwork/security/advisories · 2026-12-27 仓库 Security Advisories API 样本为空数组。"
  - "[GH:peers] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/README.md 与 https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/README.md · 仅供动画渲染与教学内容创作定位对比。"
---

# ohmwork

> 浏览器电子电路课，通过调参实验、原理图和测验练习电路基础。
>
> **状态**: `active` · **总分** 3.3/5 · **推荐度** 4/5 · 固定提交静态审阅

## 一句话总结

可调参数的电路实验。

## 总体评价

课程实验将滑块、开关和预设接入各题的数学模型。电路台另有一条描述到 SVG 的路径，按文字指定的步骤与流向展示网络。两条路径判断的对象不同。此次评阅仅覆盖快照与源码，在线站点、构建、仿真结果和助教响应均未实测 [GH:models][GH:circuit][GH:dev]。

## 推荐度：4/5

电子入门自学者和备课教师可优先试用基础课与内置电路，对照公式、读数和每一步电流路径。启用助教前应确认模型数据传输范围，涉及实物设计时另查元件手册和额定条件 [GH:readme][GH:dev][GH:reviewlesson]。

## 优势

1. 滑块与切换控件可直接改变模型输入，并在同页更新读数、算式或波形 [GH:models][GH:readme]。
2. 电路台可点选元件与网络、逐步高亮、缩放平移，并显示助教改图前后的部件变化。内置图允许没有模型凭据的读者参加练习 [GH:circuit][GH:bench]。

## 劣势

1. 不同实验各有固定拓扑与参数假设。迁移到任意器件、复杂拓扑或板级环境需要另建模型和实测 [GH:models][GH:reviewlesson]。
2. AI 拟图的人工抽样和语法统计分别记录。跨题型、跨语言和真实负载下的可靠性仍需验证 [GH:circuit]。

## 适合什么场景

- 先预测再拖动电阻值，观察欧姆定律或串并联变化。用内置电路逐步讲解继电器驱动和续流路径 [GH:models][GH:circuit]。
- 让学生提交对 AI 原理图的复核依据，讨论瞬态、数据手册条件和散热余量 [GH:reviewlesson]。

## 不适合什么场景

- 通用网表求解、PCB 编辑或导出、器件选型签核，以及带真实电气风险的施工依据 [GH:circuit][GH:reviewlesson]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Manim | Python 场景动画渲染工具 | Manim 由作者编写场景和时间线。ohmwork 交付带参数控件的现成电路课 [GH:peers][GH:readme] |
| Math-To-Manim | 从提示或论文素材生成教学影片 | 创作产物包括场景代码与影片。ohmwork 的交互状态由读者在课页和电路台直接操作 [GH:peers][GH:bench] |

在 `education-resourses/interactive-teaching-tools` 范围内比较相邻工作环节。比较表仅说明定位，未作同口径的十维对照测试 [GH:peers]。

## 它能做什么

能力 3/5。欧姆定律和串并联实验按固定模型更新读数，RC 滤波器按解析式计算增益与相位。二极管实验在正向单电源串电阻回路内，用二分搜索匹配电阻支路的电流与 Shockley 模型电流。读数依赖各课选择的理想元件、参数和边界条件 [GH:models]。

助教将连线写成 `circuit` 文本块，前端解析元件、引脚、网络和 `step`、`flow` 指令，再确定性布局并绘图。解析可发现部分语法、接线和限流问题。布局检查从画面反查连通性。电路台流动圆点沿声明路径表示方向，元件状态和路径来自讲解数据，显示结果不能判定实际电流、器件工作点或电路是否可用 [GH:circuit][GH:bench]。

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 浏览器课程 | 未测 | 未测 | 未测 | 3D 视图按需加载。可先用平面实验和内置电路 [GH:dev][GH:circuit] |
| 本地构建与可选联调 | 未测 | 未测 | 未测 | Node 22 为 CI 基线，npm 安装依赖，Vite 输出 `dist/`。账号联调另起 Node 22 SQLite 服务 [GH:dev] |

资源效率 3/5。电路文本解析有小型进程内缓存，绘图代码延迟加载。手机端帧率、资源下载和助教成本均无本次测量。基础课程无独立 GPU 要求，3D 依赖浏览器图形能力。静态 Pages 是文档部署路径，本次未核实官方 Docker 镜像 [GH:bench][GH:dev]。

## 上手体验

4/5。课程阅读和内置图无需注册或模型密钥。可从内置图选网络、翻步骤，再查看描述。助教绘图的深入思考默认按问题触发，输入框可关闭。电路台的新图、选图和差分存在页面内共享状态，旧会话重开可从其中的图块恢复，电路台自身不做持久存储 [GH:readme][GH:circuit][GH:bench]。

## 代码质量

4/5。数值模型、描述解析、布局布线、流向绘制与 UI 有明确代码边界。仓库含课程冒烟与电路测试，部署工作流配置测试和构建，连通性断言的对象是描述与图面的一致性。本次未检查 CI 结果和物理基准 [GH:models][GH:bench][GH:tests][GH:dev]。

## 可扩展性

3/5。新增课可登记目录、编写 MDX 并挂接 React 实验组件，内置图可添加同语法描述。共用课页、助教底层与账号服务在 `jim-learn`，更改共享行为需要跨仓库协调 [GH:authoring][GH:circuit][GH:dev]。

## 文档质量

4/5。中文与英文入口、课程编写说明和开发手册覆盖主要路径。电路文档公开语法、局限和作者抽样方法，真实器件条件须逐课核查 [GH:readme][GH:authoring][GH:dev][GH:circuit]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 3/5 | 2026-12-27 快照为 1812 stars、173 forks。近期有合并 PR，README 提供讨论入口，响应速度和贡献者分布未核实 [GH:meta][GH:activity][GH:readme] |
| 成熟度 | 2/5 | 2026-11 建仓，发布样本为 v0.2.0，电路台和助教控制近期加入，跨版本兼容性待观察 [GH:meta][GH:activity] |

## 安全与风险

3/5。按开发文档，自带密钥模式由浏览器直接向 DeepSeek 发送提问和相关课程上下文，密钥加密保存在浏览器。可选试用由独立账号服务转发，构建配置设有内容安全策略。浏览器密钥保护与外部数据处理未独立审计。源码顶层采用 MIT，复用开发板素材应单查课程授权，例如 Uno 图和立体板的 CC BY-SA 4.0。快照查询未见已发布仓库 GHSA，依赖安全未审计 [GH:dev][GH:license][GH:advisories]。

## 学习价值

适合对照同一概念的公式、实验代码、图示和测验，观察哪些量源于模型求解，哪些量由讲解脚本声明。也可用布线连通性测试练习为教学图形定义可验证的约束 [GH:models][GH:tests][GH:circuit]。
