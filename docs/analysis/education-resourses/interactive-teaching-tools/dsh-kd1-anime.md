---
title: "dsh-kd1-anime"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/Enthusjast/dsh-kd1-anime"
category: "education-resourses/interactive-teaching-tools"
tags: ["math-visualization", "manimgx", "deepseek-harness"]
previous_repo: ""
successor: ""
primary_language: "TypeScript"
license: "AGPL-3.0-only"
stars: 0
forks: 0
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 与固定提交的 TypeScript、Python、协议、打包和测试配置静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实"
estimated_memory: "未核实"
estimated_storage: "未核实，随独立 Python 环境、修订、视频和素材增长"
status: active
ratings:
  capability: 3
  usability: 2
  performance: 3
  code_quality: 3
  documentation: 2
  community: 1
  maturity: 2
  extensibility: 3
  security: 3
  recommendation: 2
overall_score: 2.4
sources:
  - "[GH:meta] https://api.github.com/repos/Enthusjast/dsh-kd1-anime · 2026-12-27 快照，0 stars、0 forks、REST open_issues_count 0、未归档，TypeScript，API 许可 AGPL-3.0。2026-12-14 建仓，main 固定提交 cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8 日期 2026-12-16。"
  - "[GH:legacy] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/README.md#L13-L89 · TokenWorks 0.3.2 和 dsh 0.3.0-rc.2 目标。本文件及 skills/dsh-kd1-anime/SKILL.md 和 references/scene.md 仍记录旧 JSON 工具与 revision.json。docs/compatibility.md 第 5、21–35、45–47 行是作者兼容、评测和发包说明，部分与当前源码不一致。"
  - "[GH:tool] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/src/tools/scene.ts#L49-L149 · kd1_scene 七动作、权限前置、附件与后台任务。src/index.ts 第 17–62 行为注册、技能回退和环境启动。src/skill.ts 第 1–10 行提供实际回退技能，scripts/build.mjs 第 22–38 行丢弃旧技能说明并复制 Python 示例。"
  - "[GH:protocol] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/protocol/scenes/v1.json · 原生场景调用与报告 schema。src/scenes/protocol.ts 第 6–95 行为 Ajv 校验及拒绝 exp_ 旧记录，第 47–79 行区分布局、读数和采样。src/scenes/parameters.ts 第 6–80 行校验数值参数、范围、步长与实例。"
  - "[GH:history] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/src/scenes/store.ts · 第 36–82 行是记录摘要、快照和复用键，第 148–210 行为媒体摘要及分阶段提交。src/scenes/index.ts 第 49–82、95–168、223–286 行为实验目录、快照、实例与批次处理。src/scenes/selection.ts 第 17–83、91–164 行为同刻证据绑定、版本锁和笔记交付。"
  - "[GH:player] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/src/client/player/question.tsx#L8-L74 · 暂停后同刻读取与生成可复制追问，用户手动发送。src/client/player/index.tsx 第 29–45、77–115 行显示定位，src/client/lab/state.ts 第 6–79 行处理参数与同刻对照。src/media/routes.ts 第 36–60、106–222 行为预览、测量、宿主会话事件与导出。"
  - "[GH:render] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/python/src/dsh_kd1_anime/native.py · 第 17–25 行定义分辨率、帧率及上限，第 182–218 行处理 3D 跳过布局和诊断，第 236–302 行执行场景 measure(t) 及入口，第 305–432 行重新检验和解码媒体。temporal.py 第 86–215 行为采样策略与上报缺口。固定树含 skills/dsh-kd1-anime/scenes/section_3d.py。"
  - "[GH:runtime] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/src/runtime/isolation.ts#L56-L139 · 配置、工作区权限、尝试目录、子进程与输出防护。src/runtime/capability.ts 第 12–59 行限定非 root Linux x64 或 Windows x64。python/src/dsh_kd1_anime/isolation.py 第 88–181 行为 Linux 命名空间和 seccomp，windows.py 第 130–216 行为 AppContainer 与 Job Object。"
  - "[GH:deps] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/package.json · 0.2.1，AGPL-3.0-only，dsh 0.3.0-rc.2，Node 与 pnpm 要求、包清单。python/pyproject.toml 和 uv.lock 固定 ManimGX 0.1.1，包含 NumPy、Pillow、PyAV 和 GX 字体依赖。src/runtime/setup.ts 第 92–117 行用 uv 准备 CPython 3.13，src/runtime/uv.ts 第 9–62 行校验安装包长度和摘要。"
  - "[GH:delivery] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/.github/workflows/candidate.yml#L19-L47 · 配置类型检查、单测、契约、Python 与 dsh 测试，满足门槛才上传候选件。tests/release.sh 第 9–30、114–115 行按指南及隔离能力决定是否产出完整候选件，固定树中只见旧 scene.md。src/media/export.ts 第 28–100 行输出已选学习包、PNG、清单及可选视频、源码与字幕。"
  - "[GH:license] https://github.com/Enthusjast/dsh-kd1-anime/blob/cad0713ff70b3b04f8dcd2bdc4bbd019e7e8a7b8/LICENSE · GNU AGPL v3 和 package.json 的 AGPL-3.0-only。docs/compatibility.md 第 47 行说明 tarball 与外部 ManimGX、x264、FFmpeg、字体二进制边界。src/index.ts 第 21 行为素材摘要配置，src/scenes/index.ts 第 102–120 行为素材接入条件，即 profile 授权与摘要匹配。"
  - "[GH:releases] https://github.com/Enthusjast/dsh-kd1-anime/releases · 2026-12-27 GitHub Releases API 快照为空。"
  - "[GH:issues] https://github.com/Enthusjast/dsh-kd1-anime/issues · 2026-12-27 元数据包的 Issues、PR 列表均为空。"
  - "[GH:advisories] https://github.com/Enthusjast/dsh-kd1-anime/security/advisories · 2026-12-27 仓库 Security Advisories API 快照为空。"
  - "[GH:comparisons] 同批候选定位资料。https://github.com/molly554/whiteboard-ai-tutor/blob/93357a43eba30127d250da009bd9b8d5b3da56e0/README.md#L32-L46 为板书步骤、评测和回放。https://github.com/Kombuchameister/Manicule/blob/5cd99b8a649fa417584efe571a67c5031bbdeb00/README.md#L17-L31 为原生笔记、批注与 Wolfram。"
---

# dsh-kd1-anime

> DeepSeek Harness 的数理动画插件，从场景源码生成可暂停、追问和对照的短片。
>
> **状态**: `active` · **总分**: 2.4/5 · **推荐度**: 2/5 · 固定提交静态审阅

## 一句话总结
为宿主绘制可回看图解。

## 总体评价
仓库当前注册 `kd1_scene`，由宿主组织数理讲解并生成 Python 场景，插件负责隔离执行、媒体检查和回看。README 与旧技能仍写 `kd1_visualize`、`kd1_compare`、`kd1_probe` 和参数 JSON，当前构建检测旧技能后置换为 `src/skill.ts` 的简版说明。旧 `exp_` 路径需凭原问题和已有图重写 Python 场景，当前实验以 `scene_` 标识。文章依据固定提交，未运行模型、安装测试、渲染器或隔离进程 [GH:legacy][GH:tool][GH:protocol]。

## 推荐度：2/5
面向熟悉 dsh 和 ManimGX、能审查生成场景及教学内容的开发者，可用公开题目研究渲染和复核工作流。面向教学交付前应先核对可用平台、候选包、运行时授权及二次分发许可 [GH:tool][GH:delivery][GH:license]。

## 优势
1. 源码修订、参数实例、检查批次与抽查帧各有标识和摘要。存档可绑定同一帧的读数，帮助复查讲义引用的是哪一版媒体 [GH:history]。
2. 播放器可暂停、定位和显示同刻读数，学习面板可按场景声明的范围改数值并生成对照预览。追问草稿带帧上下文，由用户复制到宿主对话 [GH:player][GH:protocol]。

## 劣势
1. `0.2.1` 候选快照的 README 安装后体验、能力表与当前代码有多处出入，公开 GitHub Release 未见。新用户需要读工具注册及配置 [GH:legacy][GH:tool][GH:releases]。
2. 模型须正确写出方程、物理条件和画面。渲染验证覆盖文件、时序和采样布局，3D 布局会标为 `skipped_3d`，画面与讲解的正确性仍需独立检查 [GH:tool][GH:render]。

## 适合什么场景
- 开发者在获准的本地工作区做投影、割线趋近等短动画，用同一时刻的帧与读数讲解数值参数改变带来的影响 [GH:tool][GH:protocol][GH:render][GH:player]。

## 不适合什么场景
- 学校统一布置作业、追踪学生掌握度、自动评价证明，或把未经独立核对的场景读数用于专业仿真 [GH:history][GH:player][GH:render]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Whiteboard AI Tutor | 板书协议、可回放实验和模型比较 | 交付 JSON 绘图操作。dsh-kd1-anime 交付可检查的 Python 场景快照与媒体 [GH:comparisons][GH:tool] |
| Manicule | Apple 手写笔记、批注与可选 CAS | 在手写页组织演算与结果。dsh-kd1-anime 围绕渲染批次、参数实例和时间点读数提供对照 [GH:comparisons][GH:player] |

上述同批项目按 `education-resourses/interactive-teaching-tools` 范围做定位对比，未按同一 10 维度框架重审 [GH:comparisons]。

## 它能做什么
能力 3/5。`inspect` 选择工作区内的 Python 源文件及 ManimGX 类，可指定基准修订和数值参数。`frame`、`render`、`measure` 分别交付静图、视频及场景 `measure(t)` 读数，`describe` 查询历史，`select` 与 `notes` 按步骤存档并生成笔记。协议 `protocol/scenes/v1.json` 经 Ajv 验证，区分请求的时刻、解码出的实际帧时间与场景声明的物理时间。读数含单位、条件、方法或未定义原因，可用作讲解材料。`measure(t)` 执行场景作者写入的函数，公式、误差和实验设定须独立核查 [GH:tool][GH:protocol][GH:render][GH:player]。

`kd1-experiments/scene_…/<revision>/` 保存 `scene.py`、`source.json` 和分批输出，提交前核对源码、基准、媒体和摘要。`select` 再将经检查的批次、抽查帧和可选同刻测量绑定到独立版本，`notes` 生成带 PNG 的 Markdown。宿主会话保存插件事件，播放器可复用作品和测量。可证的持久内容是场景、选版、媒体、读数和会话收据，未见掌握度、评分或跨课学习档案 [GH:history][GH:player]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 宿主、播放器与已保存媒体 | 未核实 | 未核实 | 未核实 | README 面向 TokenWorks 0.3.2 和 dsh 0.3.0-rc.2。代码含 Web 客户端及宿主接口 [GH:legacy][GH:deps][GH:player] |
| 隔离计算与媒体渲染 | 未核实 | 未核实 | 未核实 | `pythonScenes` 默认关闭。当前执行门槛为非 root Linux x64 或 Windows x64 AppContainer，并需可写本地工作区 [GH:tool][GH:runtime] |

性能 3/5。ManimGX 0.1.1 及 PyAV 等装在独立环境，未指定解释器且获运行授权时，uv 0.12.1 路径准备 CPython 3.13 和锁文件依赖。PNG 抽帧与 H.264 MP4 的 draft、final 分别为 720p、1080p，30 fps，最长 20 秒。已有批次可按快照和参数复用，动态场景仍需执行和校验。没有本轮 CPU、内存、时间或吞吐量实测。作者记录 Linux 软件渲染路径，未证明独立 GPU 为必需。未核实官方 Docker 镜像 [GH:deps][GH:render][GH:history][GH:legacy][GH:releases]。

## 上手体验
2/5。应先确认 host 版本、`pythonScenes`、专用解释器和实际可用的隔离机制。README 描述桌面安装目标，作者文档的桌面包尚待实机验收。仓库 CI 可构建候选，`tests/release.sh` 对缺完整指南的源码快照只走代码包验证，不发完整候选件 [GH:legacy][GH:tool][GH:runtime][GH:delivery]。

## 代码质量
3/5。TypeScript 层处理协议、路径、工作区权限、修订和媒体发布，Python 层负责场景、采样与独立媒体解码。仓库有单测、契约和宿主测试配置。CI 根据隔离可用性区分验收路径，本轮未运行，文档和分发口径的漂移会增加维护成本 [GH:tool][GH:render][GH:delivery][GH:legacy]。

## 可扩展性
3/5。可编写 ManimGX 场景及 `measure(t)`，用声明控制数值参数范围与步长。检查器可报告采样点、最大间隔与预算耗尽，帧间的遮挡或越界仍可能漏检。三维可走原生场景路径，布局检查对它显式跳过。新增运行后端或更换宿主需适配固定 API 和隔离机制 [GH:protocol][GH:render][GH:deps][GH:runtime]。

## 文档质量
2/5。旧 JSON 工具说明与源码当前入口冲突，README 的上限和状态路径亦已变动。当前可据工具表、原生 schema、简版技能和 `.py` 样例理解行为 [GH:legacy][GH:tool][GH:protocol][GH:render]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 1/5 | 0 stars、0 forks。本次 Issues 和 PR 快照为空，缺少公开反馈样本 [GH:meta][GH:issues] |
| 成熟度 | 2/5 | 当前包版本为 0.2.1，GitHub Releases 快照为空。候选包依赖宿主 RC，当前旧场景需改写，桌面和配置组合范围仍待复核 [GH:deps][GH:releases][GH:protocol][GH:delivery][GH:legacy] |

## 安全与风险
3/5。原生路线会执行场景 Python，默认显式禁用，要求工作区权限和专用隔离进程。Linux 源码配置命名空间和 seccomp，Windows 使用 AppContainer 和 Job Object。场景素材须按路径和摘要在 profile 预先授权，媒体发布前校验摘要并重新解码。启用后首次依赖准备可能联网，宿主模型与附件的传输另由宿主控制。已选学习包可包含截图、笔记、清单、视频、字幕和场景源码。项目包声明 AGPL-3.0-only，重新分发或网络提供修改版本时应核对义务。原生 GX、编解码器、字体和工作区素材须逐项确认许可。此次未查到已发布的仓库 GHSA，隔离、依赖和实际平台安全未审计 [GH:runtime][GH:deps][GH:tool][GH:delivery][GH:license][GH:advisories]。

## 学习价值
可追踪从数理解释到可检查媒体的各层证据，把公式和参数、实际帧时间、源文件修订、布局采样、媒体完整性和人工验算各自记录下来 [GH:protocol][GH:history][GH:render]。
