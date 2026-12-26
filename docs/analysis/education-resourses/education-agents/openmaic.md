---
title: "OpenMAIC"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/THU-MAIC/OpenMAIC"
category: "education-resourses/education-agents"
tags: ["ai-classroom", "multi-agent", "project-based-learning"]
previous_repo: ""
successor: ""
primary_language: "TypeScript"
license: "MIT"
stars: 49320
forks: 7538
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照与固定提交源码、文档静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实"
estimated_memory: "未核实"
estimated_storage: "未核实，包含数据库、素材、生成产物及可选项目检查点"
status: active
ratings:
  capability: 4
  usability: 3
  performance: 3
  code_quality: 4
  documentation: 4
  community: 4
  maturity: 3
  extensibility: 4
  security: 2
  recommendation: 3
overall_score: 3.4
sources:
  - "[GH:meta] https://api.github.com/repos/THU-MAIC/OpenMAIC · 2026-12-27 快照，公开、未归档，TypeScript，GitHub 许可字段为 MIT。49320 stars、7538 forks、83 open_issues_count（含开放 PR）。2026-03-11 创建，固定提交 cc17d7fe578045bb1d767e92563f318156bdf550（2026-12-26 UTC）。"
  - "[GH:releases] https://api.github.com/repos/THU-MAIC/OpenMAIC/releases?per_page=3 · 样本 v1.7.1（2026-12-22，供应商传输修复）、v1.7.0（12-18，四阶段项目式课堂及生成项目）、v1.6.1（12-04，工作台附件和上下文上限恢复）。https://github.com/THU-MAIC/OpenMAIC/releases/tag/v1.7.1 · 发布说明。"
  - "[GH:pulls] https://api.github.com/repos/THU-MAIC/OpenMAIC/issues?state=open&per_page=5 · 开放条目首五项均为 PR。https://github.com/THU-MAIC/OpenMAIC/pull/2889 · 开放，拟修复编辑后测验草稿选项。https://github.com/THU-MAIC/OpenMAIC/pull/2888 · 开放，拟修复删除课程时调用管理员接口。https://github.com/THU-MAIC/OpenMAIC/pull/2886 · 已关闭，标题为切换课程后保存重生成旁白。样本状态不作为修复已交付的证据。"
  - "[GH:readme] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/README.md · 项目定位、场景类型、更新、模型槽位、内建数据库、Runtime、自建 Compose、API 与集成说明。"
  - "[GH:generation] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/generation/run/engine.ts · 调研、等待或自动确认大纲、分场景内容及动作、并行媒体与阶段恢复。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/app/api/generation-runs/%5Bid%5D/confirm-outline/route.ts · 大纲确认入口。"
  - "[GH:grounding] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/app/api/parse-pdf/route.ts · 文档提取入口和 unpdf 回退。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/generation/steps/outline.ts · 有界文档文本、图像与调研正文进入大纲推理。"
  - "[GH:playback] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/playback/engine.ts · 讲解、暂停恢复、插话与游标。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/courses/progress.ts · 按学习者和课程读写回放位置。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/chat/pi/tools/classroom-actions.ts · 注册白板与聚焦动作，所选元素模式有请求级目标限制。"
  - "[GH:pbl-doc] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/pbl/v3/README.md · 样例、四阶段、草稿与持久化、运行条件。该文档开头保留较窄的内置项目范围。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/pbl/v3/LIVE-ACCEPTANCE.md · 作者记录 2026-10 的真实服务试验，标注旧原型范围和边界。"
  - "[GH:pbl-state] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/pbl-v3/store.ts · PostgreSQL 学习状态、活动、事件与授权记录。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/pbl/v3/domain/orchestration/transition.ts · 学习动作和阶段转换。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/pbl-v3/stage-exit.ts · 检查已存计划、源文件修订和测试通过条件。"
  - "[GH:pbl-tools] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/pbl-v3/runner-tools.ts · 按角色、阶段、拥有者、租约和沙箱授权绑定工具。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/pbl-v3/generation/operations.ts · 草稿修订验证，发布绑定已验证修订。"
  - "[GH:deploy] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/packages/docs/content/docs/deployment.mdx · 长驻 Node、PostgreSQL、Docker 本地构建与 Runtime。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/docker-compose.yml · 默认 app 和 PostgreSQL 16，另有 Runtime 及使用 Chromium、FFmpeg 的视频导出配置。未核实官方预构建镜像。"
  - "[GH:trust] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/proxy.ts · 匿名 owner 与 ACCESS_CODE 入口检查。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/packages/docs/content/docs/hosting.mdx · 单用户、身份及共享实例配置。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/lib/server/sandbox/README.md · 沙箱授权、检查点和隔离条件。"
  - "[GH:tree] https://github.com/THU-MAIC/OpenMAIC/tree/cc17d7fe578045bb1d767e92563f318156bdf550 · 源码含锁文件、CONTRIBUTING、测试与 Playwright 场景。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/.github/workflows/ci.yml · CI 配置。https://github.com/THU-MAIC/OpenMAIC/tree/cc17d7fe578045bb1d767e92563f318156bdf550/packages/%40openmaic · 生成、存储、渲染、编辑、导入、导出等包。"
  - "[GH:license] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/LICENSE · 主仓库 MIT。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/README.md#third-party-components · mathml2omml 为 LGPL-3.0-or-later，pptxgenjs 为第三方 MIT，各自适用于包内文件。https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/packages/%40openmaic/renderer/font-licenses/ZcoolHappy-LICENSE.txt · 字体另有授权及署名。"
  - "[GH:advisories] https://api.github.com/repos/THU-MAIC/OpenMAIC/security-advisories?per_page=3 · 2026-12-27 取最近三项，均为 high。https://github.com/THU-MAIC/OpenMAIC/security/advisories/GHSA-3qc9-r3w9-wqhp · provider 响应解压大小，THU-MAIC/OpenMAIC <=1.7.0，修复 1.7.1。https://github.com/THU-MAIC/OpenMAIC/security/advisories/GHSA-jjww-r99g-fw25 · 媒体代理响应上限，npm openmaic <=1.6.1，修复 1.7.0。https://github.com/THU-MAIC/OpenMAIC/security/advisories/GHSA-r2xp-m5r2-g7xj · 服务端模型授权；npm openmaic <=1.1.3 与 1.2.0-rc.1 两个范围，修复版本分别为 1.1.4、1.2.0-rc.2。"
  - "[GH:learnharness] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/README.md · 探测、分步教学、练习与本地知识图谱。"
  - "[GH:trace] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/README.md · 实时语音、共享白板和资料问答。"
---

# OpenMAIC

> 把主题和资料生成可播、可提问的课程，为编程项目提供由学习者操作推进的阶段流程。
>
> **状态**: `active` · **总分**: 3.4/5 · **推荐度**: 3/5 · 固定提交静态审阅

## 一句话总结
支持插话和测验的 AI 课堂。

## 总体评价
制作者可审核大纲，学习者可暂停、续播和插话。项目式课堂还要求学习者提交决定、接受已存计划、运行或复查测试、作答并主动推进。服务器保存回放位置及项目记录，大纲和场景生成另有独立进度。本次仅静态审阅，未运行模型、课堂、部署或沙箱。仓库内历史实测属于作者记录，覆盖旧原型和有限样例 [GH:generation][GH:playback][GH:pbl-state][GH:pbl-doc]。

## 推荐度：3/5
适合有教研人员审核内容、有人维护 PostgreSQL 和长驻 Runtime 的团队先做内部样课。使用已修补的发行版，先确认访客身份、服务器模型额度与课程资料出站策略。编程项目还需单独确认沙箱、检查点和成本 [GH:deploy][GH:trust][GH:advisories][GH:pbl-doc]。

## 优势
1. 生成与授课分别保存状态。作者可确认大纲，学习者离开后可找回课程播放位置 [GH:generation][GH:playback]。
2. 项目学习由宿主根据学习者操作和已保存证据推进。计划、源代码修订、测试结果与测验形成可检查的阶段记录 [GH:pbl-state][GH:pbl-doc][GH:pbl-tools]。

## 劣势
1. 上传文档的文本和图像可进入提示，抽样路径未证实生成课堂会逐项引用页码或核对数学推导。项目测试覆盖指定断言，数学内容与教学效果仍需复核 [GH:grounding][GH:generation][GH:pbl-state]。
2. 运行面包含长驻进程、数据库和可选媒体或沙箱。发布说明记录迁移与传输修复，开放 PR 样本仍见测验草稿和课程操作调整 [GH:deploy][GH:releases][GH:pulls]。

## 适合什么场景
- 教师将公开讲义改成内部试学课程，让学生暂停讲解并就当前元素提问。具备沙箱运维条件的团队也可试行有明确测试目标的编程项目 [GH:readme][GH:playback][GH:pbl-doc]。

## 不适合什么场景
- 要求模型独立认证数学解答、要求上传资料逐条可溯源的高风险评估，或以个人 Compose 默认设置接入互不信任的学习者 [GH:grounding][GH:pbl-state][GH:readme][GH:trust]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| LearnHarness | 个人探测、教学与练习代理 | 以个体会话和知识图谱组织学习。OpenMAIC 以可生成的课程场景和项目进度组织课堂 [GH:learnharness][GH:readme][GH:pbl-state] |
| Trace | 实时语音加共享白板辅导 | 围绕学习者当前画面与口头问题工作。OpenMAIC 提供场景播放与项目阶段控制 [GH:trace][GH:playback][GH:pbl-state] |

仅列 `education-resourses/education-agents` 同批样本的定位，未做同任务实测或归一比较 [GH:learnharness][GH:trace]。

## 它能做什么
能力 4/5。生成运行按配置执行网络调研、模型大纲、确认、逐场景内容和动作，媒体可并行。课程可含幻灯片、测验、交互页和项目。课堂代理可通过已注册工具板书或聚焦元素，某些对选中元素的请求有目标限制。播放游标按学习者与课程保存。PBL v3 按里程碑执行讨论与决策、确认计划、编写与测试、总结与测验。模型负责讲解、写计划或代码，学习者发起下一阶段，宿主检查版本、产物和提交结果。项目学习状态由 PostgreSQL 持久化，当前文件恢复依赖沙箱检查点。工作台发布生成项目另有已验证草稿修订门槛。内置项目文档开头的范围只覆盖已安装项目，生成项目路径以固定提交的操作实现和发布说明为准 [GH:generation][GH:playback][GH:pbl-doc][GH:pbl-state][GH:pbl-tools][GH:releases]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 本机课程生成和授课 | 未核实 | 未核实 | 未核实 | 支持平台上可用随安装提供的本地 PostgreSQL，另须保留 `data/` |
| 共享部署、PBL 与可选视频导出 | 未核实 | 未核实 | 未核实 | 长驻 Web、Runtime 及 PostgreSQL 16。项目另配共享沙箱和持久检查点，视频可另启 Chromium 与 FFmpeg 服务 |

资源效率 3/5。源码路径要求 Node.js ≥24、pnpm ≥10。官方文档提供 Dockerfile 与 Compose 自建路径。`docker_support: false` 表示本次未核实官方预构建镜像。远程模型路径没有本地 GPU 前置条件。大纲、场景、互动、媒体和沙箱均有独立开销，按功能配置的远程服务也会影响费用。未测吞吐、峰值内存、成本或项目并发上限 [GH:readme][GH:deploy][GH:generation][GH:pbl-doc]。

## 上手体验
3/5。本地开发可从模型配置示例和内建数据库起步，常规部署需配置数据库和数据卷。PBL v3 样例额外要求开启 agent runtime、配置 `agent` 模型、沙箱及检查点。托管演示由作者提供，未作为自建路径的验证证据 [GH:readme][GH:deploy][GH:pbl-doc]。

## 代码质量
4/5。服务端生成步骤、回放引擎、项目状态转换及授权工具各有源码入口。锁文件、测试和 CI 配置可查，课程、数据库、Runtime 及沙箱交界增加端到端验证负担。未查 CI 实跑覆盖率 [GH:tree][GH:generation][GH:playback][GH:pbl-state][GH:pbl-tools]。

## 可扩展性
4/5。模型按能力配置槽位，生成、渲染、存储与导出拆成包，文档提供 CLI 和 Runtime API。项目教学工具受角色、阶段与授权约束，扩展课程与替换执行机制有不同接入点 [GH:readme][GH:tree][GH:pbl-tools][GH:deploy]。

## 文档质量
4/5。快速启动与部署说明覆盖数据库、模型配置、Runtime 和 Compose，PBL 文档列出操作门槛及历史实验范围。生成项目的可用范围仍需联合发布说明与源码核对 [GH:readme][GH:deploy][GH:pbl-doc][GH:pbl-tools][GH:releases]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 4/5 | 49320 stars、7538 forks，83 个开放条目含开放 PR。样本有开放和已关闭改动，维护者长期响应率与实际安装量未统计 [GH:meta][GH:pulls][GH:tree] |
| 成熟度 | 3/5 | Release 样本从 v1.6.1 到 v1.7.1，近期包含重大课堂变化和安全修复，升级前需核对数据库及配置兼容性 [GH:releases][GH:deploy][GH:advisories] |

## 安全与风险
2/5。默认 Compose 作为个人实例运行且只绑定回环，请求共享一个课程所有者。对外共享需配置入口与身份，`ACCESS_CODE` 是站点级门槛，仍需配置各自的所有权。资料文本、图片及提示可能发往模型供应商，项目代码走配置的沙箱权限。近三项已发布公告的样本包括供应商响应上限、媒体响应上限和服务器模型授权，均有公告列明的修复版本。当前部署及依赖未做安全验证。主仓库 MIT，重新分发时需分别遵守 mathml2omml、pptxgenjs 和字体条款 [GH:trust][GH:readme][GH:grounding][GH:pbl-tools][GH:advisories][GH:license]。

## 学习价值
可以沿生成运行、回放游标及 PBL 记录三条路径，研究课程编排怎样保存恢复点，阶段放行怎样引用实际版本的计划和测试结果 [GH:generation][GH:playback][GH:pbl-state][GH:pbl-tools]。
