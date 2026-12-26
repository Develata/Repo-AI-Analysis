---
title: "LearnHarness"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/amosblomqvist/learnharness"
category: "education-resourses/education-agents"
tags: ["ai-tutor", "learning-agent", "knowledge-graph"]
previous_repo: ""
successor: ""
primary_language: "TypeScript"
license: "AGPL-3.0"
stars: 19337
forks: 2253
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照与固定提交源码、文档静态审阅"
archived_reason: ""
docker_support: false
gpu_required: false
estimated_cpu: "未核实"
estimated_memory: "未核实"
estimated_storage: "未核实，随会话、图谱和生成产物增长"
status: active
ratings:
  capability: 3
  usability: 3
  performance: 3
  code_quality: 4
  documentation: 4
  community: 3
  maturity: 2
  extensibility: 4
  security: 2
  recommendation: 3
overall_score: 3.1
sources:
  - "[GH:meta] https://api.github.com/repos/amosblomqvist/learnharness · 2026-12-27 快照，公开、未归档，TypeScript，GitHub 许可字段为 AGPL-3.0。19337 stars、2253 forks、1091 open_issues_count（含开放 PR）。2026-10-16 创建，固定提交 aed774ce6885cfbaf0d1b76f308574a21c325238（2026-12-26 UTC）。"
  - "[GH:releases] https://api.github.com/repos/amosblomqvist/learnharness/releases?per_page=3 · 快照抽样 v0.9.3（2026-12-21）、v0.9.2（12-17）、v0.9.1（12-16）。https://github.com/amosblomqvist/learnharness/releases/tag/v0.9.3 附 macOS arm64 DMG、Windows x64 安装包、Linux amd64 DEB 和 x86_64 AppImage。"
  - "[GH:issues] https://github.com/amosblomqvist/learnharness/issues/1758 · 开放，报告 0.9.3 学习计划重复显示。https://github.com/amosblomqvist/learnharness/issues/1756 · 开放，报告答题输入退格留空行。https://github.com/amosblomqvist/learnharness/pull/1759 · 开放，拟加课时轮次长度、题目复杂度与自由作答设置，不能视为固定提交已交付。"
  - "[GH:readme] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/README.md · 作者说明教学法、模型与订阅、桌面附件、图谱、平台及本地存储边界。"
  - "[GH:interaction] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/architecture.md#teaching-and-practice · 探测切教学、问题等待、计划、练习和会话记忆。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/agent/tools.ts · 各阶段工具、计划节点校验、提问与输入。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/agent/teacher-agent.ts · Pi agent 与阶段、工具及停止条件组装。"
  - "[GH:session] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/server/chat-handler.ts · 显式输入、服务端权威记录、并发准入与重新组装。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/store/chats.ts · 每个会话的 JSON。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/architecture.md#conversations-and-turns · 落盘顺序、串流恢复与独立取消。"
  - "[GH:graph] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/store/graph.ts · 节点、推理链、会话检查点 JSONL 和导入源记录。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/agent/subagents/extraction.ts · 模型读原文抽取，身份审核模型不读原文，随后确定性合并。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/architecture.md#knowledge-graph-and-imports · 教师正文、导入资料、抽取覆盖与来源。"
  - "[GH:jobs] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/agent/subagents/runner.ts · 后台任务启动。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/server/jobs.ts · 持久化结果后排队送达。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/architecture.md#background-work · 后台模型请求默认并发 8、恢复范围与前台区别。"
  - "[GH:runtime] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/development.md · Node 26 构建口径、npm、插件准备、模型槽位、本地明文凭据及可信开发环境。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/getting-started.md · 桌面模型、附件、听写和导入设置。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/compaction-accounting.md · 缓存、压缩与费用估算口径。"
  - "[GH:plugins] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/plugin-architecture.md · 本地可信插件，接口、数据权限与隔离限制。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/docs/plugin-authoring.md · 扩展 API、打包与发现。"
  - "[GH:trust] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/agent/tools/file-access.ts · 可选目录策略及真实路径检查。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/agent/tools/fs-shared.ts · 另设敏感路径拒绝规则。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/proxy.ts · API 请求检查。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/SECURITY.md · 私下报告流程。"
  - "[GH:license] https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/LICENSE#L540-L551 · AGPL v3 与修改版远程网络交互的对应源码义务。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/src/agent/image-processing/LICENSE · 带独立 MIT 许可的代码。"
  - "[GH:tree] https://github.com/amosblomqvist/learnharness/tree/aed774ce6885cfbaf0d1b76f308574a21c325238 · 固定树含 Electron 配置、npm 锁文件、测试与 CONTRIBUTING。https://github.com/amosblomqvist/learnharness/blob/aed774ce6885cfbaf0d1b76f308574a21c325238/.github/workflows/ci.yml · 类型检查、测试、lint 与构建配置。"
  - "[GH:advisories] https://api.github.com/repos/amosblomqvist/learnharness/security-advisories?per_page=3 · 2026-12-27 仓库公告 API 返回空数组。"
  - "[GH:openmaic] https://github.com/THU-MAIC/OpenMAIC/blob/cc17d7fe578045bb1d767e92563f318156bdf550/README.md · 主题或资料生成互动课堂、授课代理与项目任务的定位。"
  - "[GH:trace] https://github.com/saintade/trace/blob/512d55c492123fa1c51f5835359082b0742fe06b/README.md · 实时语音、白板、PDF 和代码单元辅导的定位。"
---

# LearnHarness

> 通过探测、分步教学与独立练习组织个人辅导，把会话和知识图谱保存在本机。
>
> **状态**: `active` · **总分**: 3.1/5 · **推荐度**: 3/5 · 固定提交静态审阅

## 一句话总结
按学生作答调整教学。

## 总体评价
服务端把学习者回答写进会话，根据已提交的工具结果推进探测与教学。学习者能查看计划、答题、用侧边会话追问或停止生成。图谱保存带来源的教师陈述和导入笔记，个人掌握程度仍需结合实际作答判断。本次仅做静态审阅，课堂体验、数学正确率和费用均未实测 [GH:interaction][GH:session][GH:graph]。

## 推荐度：3/5
适合愿意配置模型、核对关键推导并自行管理文件权限的个人自学者，在可信本机用非敏感材料试用。需要改版供他人联网使用的课程团队还需审查 AGPL 义务、认证与用户隔离 [GH:runtime][GH:license][GH:trust]。

## 优势
1. 探测题、自由回忆、教学检查与练习有各自的工具和交互。侧边追问可保留在对应讲解附近 [GH:interaction][GH:session]。
2. 规划位置、会话答案和图谱来源均可追溯。查看图谱项时可以回到生成该条记录的教学会话 [GH:interaction][GH:graph][GH:readme]。

## 劣势
1. 学习计划由模型生成，等待学习者同意计划主要靠提示约束。选择题按模型预先写入的参考答案评分，自由回忆仍由模型判断。未见通用数学验算或教学效果验证 [GH:interaction][GH:graph]。
2. GitHub 样本有正式版本中的计划重复显示与答题输入问题。更细的轮次长度、题目复杂度和自由作答设置见开放 PR [GH:issues]。

## 适合什么场景
- 个人带讲义补先修知识，练习时记录信心和推理，再回看某个命题来自哪次教学。可按个人需要停用会话检索工具 [GH:readme][GH:interaction][GH:graph]。

## 不适合什么场景
- 自动给高风险考核评分、将图谱作为掌握度档案、或在默认开发设置下接入互不信任的学生和敏感材料 [GH:interaction][GH:graph][GH:runtime]。

## 与类似项目对比
| 项目 | 定位 | 相对本项目 |
|---|---|---|
| OpenMAIC | 根据主题或资料生成多场景互动课堂 | 交互围绕课程场景与项目任务展开。LearnHarness 围绕个人探测、会话与知识图谱展开 [GH:openmaic][GH:readme] |
| Trace | 实时语音与共享白板辅导 | 学习者在白板上画图、打开 PDF 或改代码。LearnHarness 的主要输入是分步提问、回答和练习 [GH:trace][GH:interaction] |

仅列 `education-resourses/education-agents` 同批样本的定位，未做同任务实测或归一比较 [GH:openmaic][GH:trace]。

## 它能做什么
能力 3/5。`probe_done` 成功后由宿主切换到教学 agent。`plan_init` 校验并存入 Mermaid DAG，问答位置由带节点标记的工具调用推导。等待中的题目收到学习者答案才补写实际工具结果。练习工具限制一题进行，`conclude` 记录结论并揭示预设解答。资料支持路径读取、PDF 后台处理与可选网络研究。模型从教师正文或导入笔记抽取命题，审核者处理命题身份，合并时保留来源。持久化计划记录教学路径，已保存问答记录学习过程，图谱也可吸收未经作答的讲解。上下文压缩和提供方缓存用于推理，掌握程度仍需另行判断 [GH:interaction][GH:session][GH:graph][GH:jobs][GH:runtime]。

## 运行环境与资源占用
| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| Electron 或本机 Next | 未核实 | 未核实 | 未核实 | 会话 JSON、图谱 JSONL、任务和生成产物写本地 |
| 远程模型或自选本地模型 | 随提供方 | 随提供方 | 随模型配置 | 远程推理无本地 GPU 前置条件，本地模型及听写另计 |

资源效率 3/5。桌面有三平台发布包，开发按 Node 26、npm 锁依赖及 `plugins:setup` 准备。未核实官方 Docker 镜像。一次互动可触发多次前台推理，抽取、身份审核和 PDF 等后台任务另有模型调用。文档所述后台请求并发默认 8，范围为单进程。压缩与缓存影响用量，价格计量不覆盖订阅、CLI 与未定价终端，实际用量与时延待测 [GH:releases][GH:runtime][GH:session][GH:graph][GH:jobs]。

## 上手体验
3/5。平台安装包省去源码构建，首次模型教学仍需配置连接和 Strong、Cheap、Vision 槽位。附件权限、可选搜索和听写需要单独配置 [GH:readme][GH:runtime][GH:releases]。

## 代码质量
4/5。会话入口、原生消息、后台交付及图谱存储各有接口。固定树含锁文件和自动化测试，CI 定义类型检查、测试、lint 和构建。单进程文件协调和图谱多文件写入仍有一致性边界。测试结果与覆盖率未复核 [GH:session][GH:jobs][GH:graph][GH:tree]。

## 可扩展性
4/5。可编辑系统提示并设置自定义 OpenAI 兼容服务。插件 API 支持注册会话类型、问题、练习、工作进程和界面。会话类型有固定绑定和兼容性检查，插件停用后相关会话可能只读 [GH:readme][GH:plugins][GH:session]。

## 文档质量
4/5。开发、模型、架构和插件作者文档能查到安装路径、会话准入、调度和计费边界。界面流程和排错效果仍待实际使用验证 [GH:runtime][GH:interaction][GH:jobs][GH:plugins]。

## 社区与成熟度
| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 3/5 | 19337 stars、2253 forks，1091 个开放条目含开放 PR。样本见缺陷反馈和待审改动，响应率未统计 [GH:meta][GH:issues] |
| 成熟度 | 2/5 | 2026-10 创建，最近三项 Release 属 0.9，最新 v0.9.3 提供跨平台安装包。仍有发布版交互缺陷报告，长期兼容性待观察 [GH:meta][GH:releases][GH:issues] |

## 安全与风险
2/5。文件工具受敏感路径拒绝规则及可选目录约束，开放设置仍可能在进程用户权限内广泛读取。配置远程服务会把相关上下文送给供应商。保存的认证数据采用限制权限的明文文件。Web 开发的 Host 与同源检查不提供用户认证，社区插件信任边界也不等同于沙箱。主仓库适用 AGPL v3，修改版支持远程交互时应按第 13 条处理对应源码，独立许可组件另查。本次仓库公告 API 返回空数组，依赖安全未审计 [GH:runtime][GH:readme][GH:trust][GH:plugins][GH:license][GH:advisories]。

## 学习价值
可研究如何把模型生成的提问转换为可等待、可回放的学习者输入，再用独立的持久化记录区分计划访问、实际作答和带出处的知识抽取 [GH:interaction][GH:session][GH:graph]。
