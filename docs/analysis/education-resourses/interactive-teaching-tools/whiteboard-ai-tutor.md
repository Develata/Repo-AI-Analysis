---
title: "Whiteboard AI Tutor"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/molly554/whiteboard-ai-tutor"
category: "education-resourses/interactive-teaching-tools"
tags: ["whiteboard", "teaching-protocol", "benchmark"]
previous_repo: ""
successor: ""
primary_language: "HTML"
license: "MIT"
stars: 663
forks: 38
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 与固定提交的源码、协议、方法及仓库实验记录静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实"
estimated_memory: "未核实"
estimated_storage: "未核实，复现实验会增加 JSONL、脚本和渲染件"
status: active
ratings:
  capability: 3
  usability: 4
  performance: 3
  code_quality: 3
  documentation: 4
  community: 3
  maturity: 2
  extensibility: 3
  security: 3
  recommendation: 3
overall_score: 3.1
sources:
  - "[GH:meta] https://api.github.com/repos/molly554/whiteboard-ai-tutor · 2026-12-27 快照，663 stars、38 forks、REST open_issues_count 7（含 PR）、未归档，HTML、MIT。2026-11-11 建仓，main 固定提交 93357a43eba30127d250da009bd9b8d5b3da56e0 日期 2026-12-18。"
  - "[GH:readme] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/README.md · 第 25–59 行说明 Lynote 关联项目、研究定位、静态播放器与 Skydive 边界，第 61–75 行为同题比较及打印，第 117–133、314–339 行为实验失败与限制，第 262–292 行为启动和复现，第 350–352 行为代码许可和实验输出用途。"
  - "[GH:protocol] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/protocol/PROTOCOL.en.md#L3-L68 · 冻结 v1 的英文参考译本。中文 PROTOCOL.md 用作统一提示词。JSON 步骤、六种绘制操作、对象 ID、续讲快照和测试口径。"
  - "[GH:player] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/player/index.html · 第 91–94、348–364 行为导出状态，第 150–151 行禁用板件课程 PDF，第 559–574 行从已存 JSON 拼接回放，第 601–607 行为本地渲染产物保存，第 714–728 行加载样例。docs/FONT-COMPATIBILITY.md 第 3–10 行给出单个 macOS Chrome 字体案例。"
  - "[GH:runner] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/bench/run.py#L130-L177 · 预算、调用与落盘。bench/providers.py 第 60–69、78–128 行为固定 OpenRouter 上游和 SSE HTTP 调用。bench/scenarios.py 第 12–40 行载入冻结提示、脚本与板书快照。bench/common.py 第 18–34 行读环境变量或当前用户 Windows 注册表并处理部分错误文本。requirements.txt 声明 httpx>=0.27。"
  - "[GH:server] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/serve.py#L14-L53 · 只监听回环地址，服务仓库根目录，POST 保存到 results，无模型或用户账户端点。"
  - "[GH:method] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/docs/METHOD.md · 第 5–43 行为矩阵、时延取点和预置续讲，第 72–105 行为筛样、模型盲评、最终帧、人工核对未完成。results/leaderboard.json 与 results/review/ 为仓库公开的聚合及样本。"
  - "[GH:widgets] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/docs/INTERACTIVE.md#L37-L138 · 四份手写课、供需与四季两个板件、拖动和答题事件、独立 54 调用实验及确定性检查限制。浏览器端由 player/widgets/runtime.js、supply-demand.js 和 seasons.js 实现，协议见 protocol/PROTOCOL-v1.1-widgets.md。"
  - "[GH:releases] https://github.com/molly554/whiteboard-ai-tutor/releases · 2026-12-27 快照显示 v0.2.0（2026-11-24，同题比较与筛选）、v0.3.0（2026-11-24，PDF 预览）、v0.4.0（2026-11-26，实验性板件及独立评测）。"
  - "[GH:issues] https://github.com/molly554/whiteboard-ai-tutor/issues/3 为手动改板书请求，https://github.com/molly554/whiteboard-ai-tutor/issues/7 为交点及标注，https://github.com/molly554/whiteboard-ai-tutor/issues/9 为导出 PDF 请求，三项仍开放。https://github.com/molly554/whiteboard-ai-tutor/pull/15 为开放的 mark_intersection 原型，https://github.com/molly554/whiteboard-ai-tutor/pull/14 为 2026-12-14 已合并的字体兼容说明。"
  - "[GH:license] https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/LICENSE · MIT 文本。README 第 350–352 行把 results 模型输出说明为供研究比较。固定 tree 的材料含 JSON、评审与渲染件，未单列其完整权利清单。"
  - "[GH:advisories] https://github.com/molly554/whiteboard-ai-tutor/security/advisories · 2026-12-27 仓库 Security Advisories API 快照为空。"
  - "[GH:comparisons] 同批候选定位资料。https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/README.md#L17-L31 为手写笔记原生助手。https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/src/tools/scene.ts#L49-L92 为数理场景工具。"
---

# Whiteboard AI Tutor

> 用可回放的 JSON 板书和实验记录，观察模型如何绘图、解释并接续预设追问。
>
> **状态**: `active` · **总分**: 3.1/5 · **推荐度**: 3/5 · 固定提交静态审阅

## 一句话总结
教学白板协议与模型评测。

## 总体评价
公开站点是回放与评测画廊。核心材料是冻结的中文提示词、模型生成的板书步骤、打断场景输入与盲评结果。Python runner 可用自备凭据真实请求模型，当前网页按记录播放，随堂输入的学生问题需要另行集成模型调用。本次静态审阅未调用模型、播放站点或复现实验 [GH:readme][GH:player][GH:runner]。

## 推荐度：3/5
面向要研究模型绘图协议或设计课堂白板交互的开发者，适合先审查几份同题回放与错误样本，再决定是否复现。用于教学时应先由教师核对选中的文字和板书，接入真实学习者前还需补齐会话服务、数据治理与学习评估 [GH:method][GH:readme]。

## 优势
1. 白板脚本、原始运行记录和评审对应关系可以追溯。续讲场景对各模型提供同一份此前的板书，便于研究重叠、擦除和排版失真 [GH:method][GH:runner]。
2. 供需曲线和四季板件由代码计算坐标，可拖动与作答。事件数据可随白板状态检查 [GH:widgets][GH:player]。

## 劣势
1. 仓库的 64 张盲评主要看最终板书，由 Claude Fable 5.2 执行，预留的 18 张人工抽审未完成。样本、提示词和时间测量环境有限 [GH:method][GH:readme]。
2. JSON 解析、格式检查和排版提示覆盖有限，文字和图形可互相矛盾。作者报告 20 张失败板书有 12 张出现图文冲突，24 张打断样本中有 11 张覆盖旧图或清板重画 [GH:readme]。

## 适合什么场景
- 浏览勾股定理、二次函数、四季与供需等示例，观察不同模型的板书错误，或用已核对的 v1 回放打印讲义 [GH:method][GH:readme]。

## 不适合什么场景
- 需要浏览器内真人随时语音打断、任意题实时授课、手动纠错和学生进度存续的生产课堂。手动改板书有开放请求，语音及笔画中途打断仍列为后续尝试 [GH:readme][GH:issues][GH:player]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Manicule | Apple 原生手写笔记及页面语音助手 | 以个人笔记为输入与批注目标。Whiteboard AI Tutor 以可回放板书脚本和实验比较为主要交付 [GH:comparisons][GH:readme] |
| dsh-kd1-anime | 宿主内隔离的数理场景和帧读数 | 以场景源码、修订及媒体为交付。Whiteboard AI Tutor 的渲染输入是逐步绘制操作 [GH:comparisons][GH:protocol] |

上述同批项目按 `education-resourses/interactive-teaching-tools` 范围做定位对比，未按同一 10 维度框架重审 [GH:comparisons]。

## 它能做什么
能力 3/5。v1 用 `steps` 组织标题、文字解说 `say` 及 `ops`，目标是固定坐标画布。`write`、`line`、`rect`、`ellipse`、`path` 设置图元，`erase` 可按 ID、区域或整板清除。续讲输入含新问题、已有对象和步骤，播放器会拼接此前步骤与录制续讲，导出时列出当前对象和文本。浏览器的 `student_events` 记录本次板件拖动和答案，可随快照导出。仓库结果文件是实验记录，已阅读的客户端与本地服务未见账户级学习档案、跨课进度或掌握度存储 [GH:protocol][GH:player][GH:widgets][GH:server]。

`bench/run.py` 通过 `providers.py` 发流式 HTTP 请求，消费 SSE 并记录第一个可识别操作及流片段时间，随后解析和保存脚本与 JSONL。实验使用 DeepSeek 直连，Claude 与 Gemini 经 OpenRouter 且锁定厂商。打断输入由 `bench/scenarios.py` 根据固定的示例脚本、停点与快照组装。浏览器只读这些脚本和记录，runner 的流式调用在独立 Python 进程中完成。本地板件暂停等待作答时，由手写逻辑计算反馈，可手动导出白板交给模型。README 提到的 Lynote AI Tutor、AI Study Agent 以及 OpenAI 的 Skydive 是另列项目或产品 [GH:readme][GH:runner][GH:player][GH:widgets]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 浏览器回放与普通课件 PDF | 未核实 | 未核实 | 未核实 | GitHub Pages 静态站点或 Python 本地静态服务。普通 v1 课程用浏览器打印，板件课 PDF 入口禁用 [GH:readme][GH:server][GH:player] |
| 实验生成与记录 | 未核实 | 未核实 | 未核实 | Python、httpx 与所选模型 API。记录保存在脚本 JSON 和运行 JSONL [GH:runner] |

性能 3/5。主实验为六个模型、两个思考设置、五个讲解与三个续讲场景，每格三次，共 288 次生成运行。首次操作时延来自流检测，实验使用单机与当次路由，无法据此估计教学终端或实际课堂的交互延迟。仓库文档路径无需本地 GPU，未核实官方 Docker 镜像 [GH:method][GH:readme][GH:runner]。

## 上手体验
4/5。无 key 即可读静态例课、同题比较和审计画廊。复现需配置服务商和单独预检，也可用仓库的 mock API 检查调用程序。本轮未验证这些环境的可达性 [GH:readme][GH:runner]。

## 代码质量
3/5。协议、SSE 记录、播放器、评测和两个板件模块具有可追踪入口。手写的 JSON 检查与几何 linter 有明确适用范围。浏览器主要逻辑集中在播放器页面，字体回退会改动板书间距，仓库给出单个 macOS Pythagoras 样本 [GH:player][GH:runner][GH:method]。

## 可扩展性
3/5。可加场景、脚本和模型配置。v1.1 草稿允许小组件把高层参数展开为普通画板操作。独立实验为三模型、六任务、三次重复，共 54 次调用，判分主要检查结构和终态，作者记录了错判季节等语义问题。扩充主题要实现相应组件，`mark_intersection` 目前见开放原型 PR [GH:method][GH:widgets][GH:issues]。

## 文档质量
4/5。双语说明覆盖录制、协议、复现取样及评测限制。盲评方法公开了中档子样本、评审工具和预留人工审计。学习者交互的在线服务需独立设计 [GH:readme][GH:protocol][GH:method]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 3/5 | 663 stars、38 forks。#14 字体说明已合并，#3 手动纠错与 #7 高层操作仍开放，#15 是开放 PR。#9 的旧 PDF 请求仍开放，具体交付取 v0.3.0 与当前播放器 [GH:meta][GH:issues][GH:releases][GH:player] |
| 成熟度 | 2/5 | 2026-11 创建并交付 v0.2.0 至 v0.4.0 版本。v1 有冻结基准，板件仍是草稿，真实学生使用和持续授课缺少证据 [GH:meta][GH:releases][GH:widgets] |

## 安全与风险
3/5。静态回放无需密钥。Python runner 从进程环境读取 API key，Windows 可查当前用户环境变量注册表，运行日志会留模型原文和元数据。将脚本用于个人材料前要核对提供商传输和本地文件留存。`serve.py` 限回环地址并有本地写入端点，适用于复现。代码为 MIT，作者将 `results/` 描述为供研究和比较，二次分发模型输出、评审图片和字体应单独核对权利。此次未查到已发布的仓库 GHSA，未审计依赖安全 [GH:runner][GH:server][GH:license][GH:player][GH:advisories]。

## 学习价值
可把同一道题的指令、最终板书与盲评并排检查。小组件实验进一步展示了如何用代码约束交点或天体位置，以及文本与场景仍需对齐的原因 [GH:method][GH:widgets]。
