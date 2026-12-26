---
title: "Trace"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/saintade/trace"
category: "education-resourses/education-agents"
tags: ["ai-tutor", "voice", "whiteboard"]
previous_repo: ""
successor: ""
primary_language: "TypeScript"
license: "MIT"
stars: 0
forks: 0
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照与固定提交源码、文档静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实"
estimated_memory: "未核实"
estimated_storage: "未核实，浏览器白板与 PDF、服务端 SQLite 各自占用"
status: active
ratings:
  capability: 3
  usability: 3
  performance: 3
  code_quality: 3
  documentation: 3
  community: 1
  maturity: 1
  extensibility: 2
  security: 2
  recommendation: 2
overall_score: 2.3
sources:
  - "[GH:meta] https://api.github.com/repos/saintade/trace · 2026-12-27 快照，公开、未归档，TypeScript，GitHub 许可字段为 MIT。0 stars、0 forks、0 open_issues_count（含开放 PR）。2026-07-21 创建，固定提交 512d55c492123fa1c51f5835359082b0742fe06b（2026-07-21 UTC）。"
  - "[GH:activity] https://api.github.com/repos/saintade/trace/releases?per_page=3 · 返回空数组。https://api.github.com/repos/saintade/trace/issues?state=open&per_page=5 · 返回空数组。https://api.github.com/repos/saintade/trace/pulls?state=all&per_page=4 · 返回空数组。均为 2026-12-27 快照。"
  - "[GH:readme] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/README.md · Build Week 教育原型、体验路径、Node.js 22+、浏览器麦克风、HTTPS、OpenAI 服务和 tldraw 生产授权说明。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/DEVPOST_SUBMISSION.md · 作者提交材料，演示及视频 URL 为占位符。"
  - "[GH:workspace] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/components/professor-workspace.tsx · 白板工具、代码单元、撤销重做、麦克风与按会话隔开的 tldraw 持久化键。"
  - "[GH:voice] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/hooks/use-voice-professor.ts · SDK 实时工具、语义话轮打断、语音提交后抓图、生成小结、转写与切换会话后断开。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/app/api/realtime/token/route.ts · 服务端交换短期 Realtime 凭据，使用会话安全标识。"
  - "[GH:pdf] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/lib/pdf-library.ts · PDF.js 提取、IndexedDB 原件和页文本、分页搜索与至多八页读取。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/lib/pdf-actions.ts · 在现有白板 PDF 对象上切页和定位。"
  - "[GH:sessions] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/lib/session-db.ts · .data/trace.sqlite、SQLite WAL、会话记录、最近 500 条转写替换写入与 FTS5。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/app/api/sessions/route.ts · 服务端 CRUD 和文本检索入口，未见调用者身份及行级授权。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/hooks/use-local-sessions.ts · 活跃会话选取、延时提交转写。"
  - "[GH:visuals] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/app/api/visuals/compose/route.ts · 调用 gpt-5.6-sol 生成 SVG 与讲解焦点，限定 JSON 输出结构。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/app/api/images/generate/route.ts · 单独调用 gpt-image-2。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/lib/canvas-actions.ts · 截图尺寸控制、SVG 清理及白板渲染。"
  - "[GH:execution] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/lib/code-runner.ts · 浏览器 Worker 与原生执行路由分发。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/public/python-worker.js · 从 jsDelivr 加载固定版本 Pyodide 0.28.3。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/app/api/code/run/route.ts · C/C++ 入口与代码长度校验。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/src/lib/native-code-runner.ts · macOS Clang、sandbox-exec、网络拒绝、进程超时和输出上限。"
  - "[GH:tree] https://github.com/saintade/trace/tree/512d55c492123fa1c51f5835359082b0742fe06b · 固定树未见专用测试套件、CI 或 Docker 交付。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/package.json · 私有包 0.1.0、Next.js、tldraw、better-sqlite3、lint/typecheck/build 脚本。"
  - "[GH:license] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/LICENSE · 项目代码 MIT。https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/README.md#licensing · 作者注明 tldraw 使用独立条款，生产部署需查其许可。"
  - "[GH:advisories] https://api.github.com/repos/saintade/trace/security-advisories?per_page=3 · 2026-12-27 仓库公告 API 返回空数组。"
  - "[GH:learnharness] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/README.md · 探测、分步教学、练习与知识图谱。"
  - "[GH:openmaic] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/README.md · 多场景课堂、生成与多代理教学。"
---

# Trace

> 让学习者边说边操作白板、PDF 和代码，语音代理根据当轮画面选用工具。
>
> **状态**: `active` · **总分**: 2.3/5 · **推荐度**: 2/5 · 固定提交静态审阅

## 一句话总结
可插话的语音白板辅导。

## 总体评价
学习者可以插话、静音、落笔、撤销和自行编辑运行代码。浏览器在语音提交事件后尝试附带当前白板截图，再触发模型回复。重开会话可取回对应白板，PDF 原件和页文本留在浏览器，转写保存在服务端。学习小结由模型整理并绘制成白板对象。本次仅静态审阅，未运行语音、文档定位、代码或自建服务 [GH:workspace][GH:voice][GH:sessions][GH:pdf]。

## 推荐度：2/5
适合有 OpenAI 服务预算并能核查 tldraw 条款的教学交互开发者，在可信本机用公开材料考察语音白板原型。共享部署前需补足会话授权和执行隔离 [GH:readme][GH:license][GH:sessions][GH:execution]。

## 优势
1. 学习者能直接操作白板和代码单元。语音代理注册了指示位置、修改代码和运行代码等实际工具 [GH:workspace][GH:voice][GH:execution]。
2. PDF 工具返回带页号的检索片段和有界页文本，并能把白板中已有的文档对象切到指定页，便于学习者回查 [GH:pdf][GH:voice]。

## 劣势
1. 页码工具可定位来源，学习小结的页码和掌握证据仍是模型提供的字段。未见工具逐条核对引用与结论，也无数学正确性评测或确定的课程推进规则 [GH:voice][GH:pdf][GH:visuals][GH:tree]。
2. 白板与 PDF 留在浏览器侧，服务端保存转写。切换会话会断开当前语音连接，抽样路径未见把 SQLite 转写重新装入模型上下文 [GH:workspace][GH:sessions][GH:voice]。

## 适合什么场景
- 在本机用公开讲义做短时的一对一辅导实验，试验手绘、引用页回跳或先预测再运行代码的教学流程 [GH:readme][GH:workspace][GH:pdf][GH:execution]。

## 不适合什么场景
- 依靠数字化档案自动认定掌握程度的课程、禁止学习画面和语音出站的环境，或直接托管给互不信任的用户 [GH:voice][GH:sessions][GH:execution]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| LearnHarness | 个人探测、分步教学与练习代理 | 以问答和来源图谱组织学习。Trace 围绕当轮语音与白板操作 [GH:learnharness][GH:voice][GH:workspace] |
| OpenMAIC | 主题或文档驱动的多场景课堂 | 以可播课程和项目活动组织学习。Trace 从实时画面与对话选择工具 [GH:openmaic][GH:readme][GH:voice] |

仅列 `education-resourses/education-agents` 同批样本的定位，未做同任务实测或归一比较 [GH:learnharness][GH:openmaic]。

## 它能做什么
能力 3/5。Realtime 会话控制语音轮次和打断，模型可请求客户端执行查看白板、查 PDF、指示、修改或运行代码。单独的 Responses API 按严格 JSON 结构输出 SVG 和讲解焦点，图片还可调用图像生成接口。白板按会话键保存，PDF 有浏览器索引，服务端 SQLite 保存会话元数据和最近 500 条转写并支持 FTS5 查询。Learning Trace 和 Misconception Trail 是模型调用的视觉小结工具，确认同意由提示要求。代码运行结果可以支持具体预测的观察，适用范围取决于实际运行的输入和程序 [GH:voice][GH:visuals][GH:pdf][GH:workspace][GH:sessions][GH:execution]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 本机 Next.js 与浏览器 | 未核实 | 未核实 | 未核实 | Node.js 22+、麦克风及可写 SQLite 路径，浏览器另存白板和 PDF |
| 声音、视觉与代码工具 | 未核实 | 未核实 | 未核实 | 实时语音与图像走 OpenAI，Python 与 JS 走浏览器，C/C++ 走 macOS 服务端 |

资源效率 3/5。使用现代浏览器，非 localhost 的麦克风部署按文档需要 HTTPS。远程模型路径未要求本地 GPU，未核实官方 Docker 镜像。Python Worker 从 CDN 加载 Pyodide，C/C++ 另需 macOS、Clang 和 `sandbox-exec`。语音、白板图像、可选图像或 SVG、PDF 索引及运行代码均产生成本，未测用量、峰值和时延 [GH:readme][GH:voice][GH:visuals][GH:execution][GH:pdf][GH:tree]。

## 上手体验
3/5。README 提供本地安装、麦克风体验和验证命令。真实语音及视觉需服务器端 OpenAI API key，不同代码语言还要满足各自运行前提。固定提交的竞赛文件保留演示占位符 [GH:readme][GH:execution]。

## 代码质量
3/5。白板、PDF、代码执行和转写存储各有实现文件，语音 hook 同时负责模型工具注册、连接和转写。代码有锁文件和 lint、类型检查与构建入口，固定树未见专用测试套件或 CI [GH:tree][GH:voice][GH:execution][GH:sessions]。

## 可扩展性
2/5。可以修改源码中的工具定义、白板 shape 和各 API 处理函数。Realtime、视觉和图像的模型路径直接绑定 OpenAI，固定树未见面向外部的插件机制或模型适配接口 [GH:tree][GH:voice][GH:visuals][GH:workspace]。

## 文档质量
3/5。README 覆盖运行、架构、依赖授权与简短体验流程。会话恢复范围和同意规则的执行方式仍需读源码 [GH:readme][GH:voice][GH:sessions]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 1/5 | 0 stars、0 forks、0 个开放条目。开放 issue 与全部状态的 PR 样本为空 [GH:meta][GH:activity] |
| 成熟度 | 1/5 | Build Week 原型，私有包版本 0.1.0，Release 样本为空。固定提交为 2026-07-21，公开部署与兼容承诺未核实 [GH:meta][GH:readme][GH:activity][GH:tree] |

## 安全与风险
2/5。服务器交换短期语音凭据，客户端清理生成的 SVG。音频、白板截图和按工具返回的 PDF 内容可进入 OpenAI 会话。会话 API 源码未见调用者和记录所有权检查，哈希安全标识也未参与应用的身份认证。整板清空的布尔字段来自模型的工具参数。Worker 及 macOS 沙箱有超时或权限限制，适用范围仍是可信本地执行。仓库代码为 MIT，生产部署另核查 tldraw 许可。本次仓库公告 API 返回空数组，依赖安全未审计 [GH:voice][GH:pdf][GH:visuals][GH:sessions][GH:execution][GH:license][GH:advisories]。

## 学习价值
可研究语音打断之后怎样更新多模态上下文，怎样让模型用实际读取工具定位资料，以及白板、转写与可评定的学习证据如何分别留存 [GH:voice][GH:pdf][GH:workspace][GH:sessions]。
