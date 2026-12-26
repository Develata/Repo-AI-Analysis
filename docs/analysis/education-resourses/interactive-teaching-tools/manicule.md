---
title: "Manicule"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/Kombuchameister/Manicule"
category: "education-resourses/interactive-teaching-tools"
tags: ["handwriting", "math-tutoring", "whiteboard"]
previous_repo: ""
successor: ""
primary_language: "Swift"
license: "MIT"
stars: 31
forks: 3
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 与固定提交的源码、文档和测试配置静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实"
estimated_memory: "未核实"
estimated_storage: "未核实，随笔记、导入附件和录音增长"
status: active
ratings:
  capability: 3
  usability: 2
  performance: 3
  code_quality: 4
  documentation: 4
  community: 2
  maturity: 2
  extensibility: 3
  security: 3
  recommendation: 3
overall_score: 2.9
sources:
  - "[GH:meta] https://api.github.com/repos/Kombuchameister/Manicule · 2026-12-27 快照，31 stars、3 forks、REST open_issues_count 1、未归档，Swift、MIT。2026-12-03 建仓，main 固定提交 5cd99b8a649fa417584efe571a67c5031bbdeb00 日期 2026-12-23。"
  - "[GH:readme] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/README.md#L17-L129 · 平台、语音、套索、演示、隐私和学习功能。第 131–195 行为源码签名与 Wolfram 主机安装，第 229–239 行为 OwlLuna 来源、维护政策和许可。"
  - "[GH:canvas] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/docs/ARCHITECTURE.md#L43-L87 · PencilKit 画布投影、跨页墨迹、撤销与笔势。Manicule/Editor/ExternalDisplay.swift 第 33–119 行为第二屏舞台。"
  - "[GH:tutor] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/Manicule/Agent/TutorSession.swift#L546-L735 · 音频、打断、工具分发及转录日志。第 923–939 行为页面截图，第 1209–1219 行回传工具结果，第 1949 行以后分发写画，第 2522–2572 行保留、丢弃批注。Manicule/Agent/AgentLayer.swift 第 250–354 行分页面维护标记和撤销。"
  - "[GH:providers] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/Manicule/Agent/LiveVoice.swift#L178-L222 · Realtime 连接选择。Manicule/Agent/AIProviders.swift 第 72–109 行、TutorKey.swift 第 4–34 行和 ChatGPTLogin.swift 第 125–148 行为本机 Keychain。Manicule/Agent/NotesChat.swift 第 78–148、193–235 行为本地笔记选段。Manicule/Agent/TutorLog.swift 第 3–38 行说明诊断日志及开发构建条件。"
  - "[GH:math] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/Manicule/Services/MathCheckService.swift#L196-L214 · 模型规划后的检查标记。第 441–545 行映射符号、条件、数值一致和无结论，第 603–661 行接入规划模型和 Wolfram。"
  - "[GH:host] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/WolframHost/README.md#L3-L24 · Tailscale、Bearer 验证、独立工作进程、macOS 沙箱及默认资源限额。Manicule/Agent/WolframHost.swift 第 251、283、290–313 行为请求认证及本机钥匙串。"
  - "[GH:storage] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/Manicule/Storage/FlashcardStore.swift#L4-L35 · cards.json 与剪贴图随笔记保存、同步和备份，第 334–375 行持久化复习评分。Manicule/Models/Flashcard.swift 第 71–87 行为到期日、间隔、次数与最后复习时间。Manicule/Storage/NotebookPackage.swift 第 62–97、245–295 行为 manifest、墨迹和前版 manifest。"
  - "[GH:ci] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/.github/workflows/ci.yml · Xcode 27 系列配置，包含模拟器单测、UI smoke、Mac Catalyst 构建及定时 UI 测试。docs/DEVICE-CHECKS.md 第 194–219 行记录平滑与套索的真机 Pencil 检查缺口。"
  - "[GH:license] https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/LICENSE · MIT，保留 Owais Khan 与 Philipp Frey 两条版权。Manicule/Resources/Fonts/ 单列 Archivo、Bricolage Grotesque、Fraunces 的 OFL 文件。Wolfram Engine 的开发者许可见 README 第 155–173 行。"
  - "[GH:issues] https://github.com/Kombuchameister/Manicule/issues/8 · Lean 与 Maxima 为开放提案。https://github.com/Kombuchameister/Manicule/pull/6 于 2026-12-06 合并，涉及文件路径、锁、备份、数学服务商和 ChatGPT 登录。"
  - "[GH:releases] https://github.com/Kombuchameister/Manicule/releases · 2026-12-27 GitHub Releases API 快照为空。"
  - "[GH:advisories] https://github.com/Kombuchameister/Manicule/security/advisories · 2026-12-27 仓库 Security Advisories API 快照为空。"
  - "[GH:comparisons] 同批候选定位资料。https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/README.md#L32-L46 为板书协议、回放与 benchmark。https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/src/tools/scene.ts#L49-L92 为隔离场景和修订工具。"
---

# Manicule

> Apple 设备上的手写学习笔记，支持实时语音批注及可选的 Wolfram 推导检查。
>
> **状态**: `active` · **总分**: 2.9/5 · **推荐度**: 3/5 · 固定提交静态审阅

## 一句话总结
手写笔记和语音辅导。

## 总体评价
原生交互涵盖跨页书写、套索、第二屏演示及复习卡片。实时助手读取页面静帧和语音，工具调用由应用映射到笔记页。接入 Wolfram 后，模型转录和组织待检查的数式，Mac 主机执行计算。试用价值取决于 Apple 构建条件、所接服务商和对学生材料的处理要求。本次证据限于源码及文档，实机书写、同步、语音与数学结果均待实测 [GH:canvas][GH:tutor][GH:math]。

## 推荐度：3/5
面向有 iPad 与 Xcode 环境、用手写材料做个别辅导或自学的教师和学生，可以用公开题目试跑。先验证套索转录、撤销和存档，再决定是否接入语音服务与自有 Wolfram 主机 [GH:readme][GH:math][GH:host]。

## 优势
1. PencilKit 连续画布支持跨页笔迹。投屏舞台把讲义画面和激光指针发给观众，讲者在 iPad 上操作 [GH:canvas][GH:readme]。
2. 助手的临时标记可逐页撤销、舍弃或保留。推导检查可查看 Wolfram 代码、条件和各步状态 [GH:tutor][GH:math]。

## 劣势
1. 设备安装涉及 Xcode 与应用签名，iCloud 能力取决于签名配置。实时助手的文档支持范围为 iPad 和 iPhone [GH:readme]。
2. 模型需正确读取手写和选对检验式。符号检查受定义域、假设和时限影响，数值一致仍需独立复核 [GH:math]。

## 适合什么场景
- 教师在第二屏逐页讲解，学生在自己的笔记上做套索计算、保留批注和复习卡片 [GH:readme][GH:storage]。

## 不适合什么场景
- 带班级作业、教师端进度和学籍对接的统一部署，或要对任意数学证明自动签收的课程流程。已有持久化证据集中在笔记包与个人复习卡 [GH:storage][GH:math]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Whiteboard AI Tutor | 板书协议、录制回放和模型比较 | 以板书步骤和实验结果为交付物。Manicule 以用户手写笔记为交互载体 [GH:comparisons][GH:readme] |
| dsh-kd1-anime | 宿主内的数理场景渲染与修订 | 围绕场景、成片和帧读数组织。Manicule 的落点是笔记页、墨迹和批注 [GH:comparisons][GH:tutor] |

上述同批项目按 `education-resourses/interactive-teaching-tools` 范围做定位对比，未按同一 10 维度框架重审 [GH:comparisons]。

## 它能做什么
能力 3/5。iPad/iPhone 的实时会话支持学生开口打断和圈定页面片段。应用把页面静帧送到 Gemini Live、OpenAI Realtime 或配置的兼容服务，接收音频和工具调用。`TutorSession` 把快照坐标映射到页面，通过 `AgentLayer` 分发书写、高亮和按 ID 擦除助手标记等操作，并把执行结果回传模型。保留操作把标记转成笔记对象或 PencilKit 墨迹。套索可按现有假设做静默计算。Ask Your Notes 路径先在本地选取笔记和 PDF 片段。笔记包保存 manifest 和 PencilKit 墨迹，`cards.json` 还保存间隔、到期日和复习次数。源码可证这些个人复习记录，课堂互动效果及跨学生掌握度缺少验证 [GH:tutor][GH:providers][GH:storage]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 手写、演示、个人复习 | 未核实 | 未核实 | 未核实 | Apple 原生应用，可在无模型时使用 [GH:readme] |
| 实时语音与符号计算 | 未核实 | 未核实 | 未核实 | 自备服务商，Wolfram 为独立 Mac 主机，文档给出单请求默认 30 秒与 2 GB 限额 [GH:readme][GH:host] |

性能 3/5。画布按可见区域合成，录像、PDF、大笔记及实时会话均缺少本轮测量。文档要求 Xcode 27+、iPadOS/iOS 18+，Mac Catalyst 要求 macOS 26+。没有已核实的官方 Docker 镜像，文档未列专用 GPU 要求 [GH:canvas][GH:readme][GH:releases]。

## 上手体验
2/5。README 提供 Xcode 工程、签名覆盖和设备启动步骤。可先用纯手写路径，进一步配置模型、Tailscale 和 Wolfram Engine 需独立账户、设备与权限 [GH:readme][GH:host]。

## 代码质量
4/5。原生画布、笔记包、服务商接入和主机进程分开，静态可见测试与模拟器 CI 配置。Pencil 手感、Mac Catalyst 行为与第三方服务端到端覆盖仍待实测 [GH:canvas][GH:storage][GH:ci]。

## 可扩展性
3/5。可配置兼容端点和模型，自建 Wolfram 主机。引入新的页面工具、画布行为或存储模型需要维护 Swift 实现 [GH:providers][GH:tutor][GH:storage]。

## 文档质量
4/5。README 给出平台、签名、隐私和主机开通步骤，架构文档解释跨页绘制与撤销，真机清单列出待查项目 [GH:readme][GH:canvas][GH:ci]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 快照为 31 stars、3 forks。#8 是 Lean 与 Maxima 提案，#6 已合并。项目说明为个人维护，当前不接受外部 PR [GH:meta][GH:issues][GH:readme] |
| 成熟度 | 2/5 | 当前仓库于 2026-12 创建。GitHub Releases 快照为空，源码构建路径明确，发布与真机兼容性仍待验证 [GH:meta][GH:releases][GH:ci] |

## 安全与风险
3/5。服务商 API key、ChatGPT 令牌和 Wolfram 客户端 bearer token 存设备 Keychain，源码中可见 `AfterFirstUnlockThisDeviceOnly`。网络路径会把匹配的笔记片段、页面图片或麦克风音频传往所选服务，开发构建的 `TutorDebug.log` 可录入截断文本，和 README 所述仅记录用量的 API Call Log 是两条路径。笔记锁限制应用内打开，文件、备份与自选同步目录仍需访问控制。Wolfram 按文档在 Tailscale 内接受认证请求并在 macOS 沙箱执行模型提供的 Wolfram Language。文档示例在 Tailscale 网络内使用 HTTP，主机 token 与客户端 Keychain 各有副本。此项未做实机安全审计。代码采用 MIT，保留 OwlLuna 与 Manicule 两条版权。三套字体分别附 OFL，Wolfram Engine 另有许可，导入的教材、音频与附图需核对各自权利。本次未查到已发布的仓库 GHSA，依赖及外部服务安全未经审计 [GH:providers][GH:host][GH:readme][GH:license][GH:advisories]。

## 学习价值
可研究三项实现如何衔接：快照坐标映射回跨页笔记，临时层批注经过人工确认后入档，符号检查结果带条件和生成代码供人复核 [GH:canvas][GH:tutor][GH:math]。
