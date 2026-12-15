---
title: "Penpot"
created: 2026-06-18
updated: 2026-12-15
type: repository-analysis
repo_url: "https://github.com/penpot/penpot"
category: "work-tools/design-tools"
tags: ["design-tool", "prototyping", "self-hosted", "clojure", "clojurescript", "design-systems", "mcp"]
previous_repo: ""
successor: ""
primary_language: "Clojure"
license: "MPL-2.0"
stars: 63501
forks: 4564
last_checked: 2026-12-15
last_verified: 2026-12-15
evidence: "Authenticated GitHub metadata, releases, issues and advisories, pinned develop source, official docs and registry tag checks. No build, deployment, migration, collaboration, format conversion or MCP smoke, and no benchmark."
archived_reason: ""
docker_support: true
gpu_required: false
estimated_cpu: "Unmeasured. Size JVM, exporters and browser workloads separately."
estimated_memory: "Unmeasured. JVM, PostgreSQL, Valkey and headless browser export all contribute."
estimated_storage: "PostgreSQL, file/media storage and backups. Budget migration scratch space."
status: active
ratings:
  capability: 4
  usability: 4
  performance: 3
  code_quality: 4
  documentation: 4
  community: 4
  maturity: 4
  extensibility: 4
  security: 2
  recommendation: 4
overall_score: 3.7
sources:
  - "[GH] https://github.com/penpot/penpot/blob/926ab0347299e951c549412035f0fdc5ae30f8ac/README.md · product scope, open standards, integrations and paid Enterprise controls. Root LICENSE is MPL-2.0."
  - "[GH:api] https://api.github.com/repos/penpot/penpot · 2026-12-15: created_at=2015-12-29, develop, Clojure, MPL-2.0, archived=false, stars=63501, forks=4564, REST open_issues_count=904 inclusive of PRs."
  - "[GH:community] https://api.github.com/repos/penpot/penpot/community/profile and /contributors · 2026-12-15: community health=87, CONTRIBUTING and code of conduct present, contributors sample shows several recurring contributors."
  - "[GH:issues] 2026-12-15 authenticated GraphQL open counts: 773 issues, 131 PRs. Open sample https://github.com/penpot/penpot/issues/13802 (plugin-created shapes on a new page not rendered in another session) and https://github.com/penpot/penpot/issues/13804 (Inspect localization). https://github.com/penpot/penpot/pull/13807 is an open UI refactor sample."
  - "[GH:release] https://github.com/penpot/penpot/releases/tag/2.20.0 · latest stable checked 2026-12-15, published 2026-12-09 UTC. Earlier sample 2.19.5, 2.19.4, 2.19.3. Release adds MCP OAuth and describes legacy-db compatibility, snapshot RPC file-id and migration rules."
  - "[GH:runbook] https://github.com/penpot/penpot/blob/926ab0347299e951c549412035f0fdc5ae30f8ac/operations/2.20.0-unified.md · large-instance runbook for file_change partitioning, file_data storage reference and audit-log consumer changes. See release note for the audit-log consumer handover when the specified flags were enabled in 2.19."
  - "[GH:advisories] https://api.github.com/repos/penpot/penpot/security-advisories?per_page=100 · 2026-12-15 returned 37 published records: 4 critical, 11 high, 18 medium, 4 low. Samples: https://github.com/penpot/penpot/security/advisories/GHSA-9wg6-cgj3-jccq (cross-tenant file disclosure on import; penpot, >=2.4.0 through 2.18.6, fixed 2.18.7/2.19.0), https://github.com/penpot/penpot/security/advisories/GHSA-pf4p-35w6-gcqc (file read in thumbnail endpoints; penpot/penpot, <2.18.6, fixed 2.18.6), https://github.com/penpot/penpot/security/advisories/GHSA-qwhj-rchj-58mg (follow-up SVG sanitizer fix; penpot, <2.19.1, fixed 2.19.1), https://github.com/penpot/penpot/security/advisories/GHSA-22qr-rp27-j9wm (historical MCP REPL entry, range 'all', fixed 2.15.0 as reported by API, verify component/version semantics), https://github.com/penpot/penpot/security/advisories/GHSA-4937-35vc-hqjj (account takeover, API reports <=2.15.0 and patched 2.14.5, branch/version semantics require advisory-level verification)."
  - "[Docs:arch] https://help.penpot.app/technical-guide/developer/architecture/ · accessed 2026-12-15, ClojureScript/React SPA, backend and PostgreSQL architecture."
  - "[GH:changes] https://github.com/penpot/penpot/tree/926ab0347299e951c549412035f0fdc5ae30f8ac · `common/src/app/common/files/{changes,changes_builder}.cljc`, `frontend/src/app/main/data/{changes,persistence}.cljs`, `backend/src/app/rpc/commands/files_update.clj` (permission check, xact lock, process/apply changes, accepted prefix, file-change notification). This is develop-source evidence, not release verification."
  - "[GH:render] https://github.com/penpot/penpot/tree/926ab0347299e951c549412035f0fdc5ae30f8ac/render-wasm · README, Cargo.toml and docs/rendering_architecture.md describe Rust/Skia WASM and frontend/exporter build targets. Earlier 2.17.0 release https://github.com/penpot/penpot/releases/tag/2.17.0 describes prototype viewer use of WASM."
  - "[GH:code] https://github.com/penpot/penpot/tree/926ab0347299e951c549412035f0fdc5ae30f8ac · modules frontend/backend/common/exporter/render-wasm/plugins/mcp; `frontend/test/frontend_tests/data/changes_wasm_sync_test.cljs`, `mcp/packages/server/src/PenpotMcpServer.http.test.ts`, CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md and `.github/workflows/`."
  - "[Docs:self-host] https://help.penpot.app/technical-guide/getting-started/ · read 2026-12-15, official self-host guide and image publication. Compose sample at https://github.com/penpot/penpot/blob/926ab0347299e951c549412035f0fdc5ae30f8ac/docker/images/docker-compose.yaml contains frontend/backend/exporter, PostgreSQL, Valkey and optional services. Verified Docker Hub 2.20.0 tag API responses for penpotapp/backend, frontend, exporter and mcp."
  - "[Docs:MCP] https://help.penpot.app/mcp/ · read 2026-12-15, remote setup with OAuth or MCP key, local mode, session/file targeting and read/write work. The architecture details are in `mcp/README.md` and `mcp/packages/server/src/PenpotMcpServer.ts` at 926ab0347299e951c549412035f0fdc5ae30f8ac (Plugin API via connected workspace; some tools use backend directly)."
  - "[GH:FigCraft] https://github.com/storytold/figcraft/blob/2d6b9c4c4be8c007d4e0a33a925e64698662b64d/docs/penpot.md · FigCraft's Penpot 2.x ZIP bridge, coverage, warnings and limits. FigCraft README at the same revision documents the independent offline editor and preview collaboration."
---

# Penpot

> 可自托管的浏览器设计协作平台。团队在同一工作区维护设计文件、组件库和设计 token，并通过 Inspect 向开发交付设计属性。
>
> **状态** `active` · **总分** 3.7/5 · **推荐度** 4/5

## 一句话总结

需要管理团队设计文件和设计系统，又希望掌握托管环境的团队值得试点 Penpot。生产采用取决于版本维护、权限验收和迁移演练。[GH][Docs:self-host][GH:release]

## 总体评价

Penpot 的浏览器编辑器、后端、数据存储和导出构成一套完整产品。前后端共享 CLJC 的文档 change 逻辑，用户编辑先在工作区形成 commit，再交后端校验、持久化并通知其他客户端。渲染另走 Rust/Skia WASM 路径。这样可以把设计语义、权限确认与像素生成分开理解。[Docs:arch][GH:changes][GH:render]

2.20.0 的取舍集中在运行维护。旧文件数据后端的写路径退役，数据库迁移和快照 RPC 有升级要求，MCP 客户端可以在支持的实例使用 OAuth。自托管团队应把这些变化与历史安全公告一起纳入版本维护计划。[GH:release][GH:runbook][GH:advisories][Docs:MCP]

## 推荐度：4/5

对需要自托管的产品设计团队、负责设计系统和开发交付的工程团队，Penpot 值得用一个真实项目试点。验收范围包括共享组件和 token、两人同时编辑、权限、导出、数据库与素材恢复。大实例或启用了相应审计日志功能的实例应在升级前核对 2.20.0 指南。高级组织治理功能需另外确认 Enterprise 的能力和授权条件。[GH][Docs:self-host][GH:release][GH:runbook]

## 优势

1. 浏览器里把编辑、原型、组件库与设计 token 放进团队协作流程。[GH]
2. Flex、Grid 与 Inspect 提供与 Web 实现衔接的设计表达和 SVG/CSS/HTML 检视。[GH]
3. 官方提供自托管指南和公开容器镜像。工作区、存储与服务可由团队控制。[Docs:self-host]
4. 插件、API、webhook 与 MCP 面向不同的集成需求，能分别选用。[GH][Docs:MCP]

## 劣势

1. PostgreSQL、素材、Valkey、导出器、反向代理、认证和邮件带来维护成本。大型实例升级需要额外排期。[Docs:self-host][GH:release][GH:runbook]
2. 设计迁移要验证字体、布局、组件引用、交互和插件。具体到 FigCraft 交换，ZIP 路径已存在，语义保真依赖内容类型与原始资源。[GH:FigCraft]
3. 导入、共享、权限和 MCP 有已披露的严重历史缺陷。版本与暴露面需要持续管理。[GH:advisories]

## 适合什么场景

- 有运维能力且需要自托管的设计和工程团队。
- 用共享组件、设计 token、布局规则和 Inspect 维持设计交付一致性。
- 研究跨运行时文档语义、多人变更回放与浏览器渲染。

## 不适合什么场景

- 单人以离线本地文件为主，希望避开服务端文件和账户体系的工作流。
- 要求现有第三方插件、外部组件库和复杂原型直接迁移并完整保真的团队。
- 自托管团队无法及时打补丁或验证数据库与素材恢复。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|------|------|-----------|
| FigCraft | Rust 原生设计与原型编辑器 | FigCraft 支持先离线编辑，再发布文件到预览阶段的协作服务。Penpot 以浏览器、团队项目和后端文件为中心。FigCraft 提供 Penpot 2.x ZIP 转换，存在字体与布局等限制。[GH:FigCraft][GH][Docs:arch] |

两篇条目均按同一 wiki 维度分析。本轮比较产品和状态边界，团队迁移和格式互操作仍待实测。

## 它能做什么

评分 4/5。上游资料覆盖界面与原型、多人编辑、组件和变体、token、Flex/Grid 和 Inspect。对自动化，插件提供工作区操作接口，API 和 webhook 服务集成，MCP 可连接有相应访问权限的工作区。Enterprise 有另行标注的付费管理能力。复杂资产的迁移保真、设计生成代码的可交付程度和多人编辑负载需要在代表性项目上验收。[GH][Docs:MCP][GH:changes]

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|------|-----|------|------|------|
| 小团队自托管 | 未实测 | 未实测 | 数据库、素材和备份 | 官方 Compose 样例包含 frontend、JVM backend、exporter、PostgreSQL、Valkey。[Docs:self-host] |
| 复杂画布、频繁导出或大实例升级 | 分别观察浏览器、JVM 和导出器 | 同时考虑浏览器与服务端峰值 | 评估表增长和迁移空间 | 2.20.0 大实例 runbook 以数据库规模和配置为条件。[GH:release][GH:runbook] |

- **运行时** 浏览器 ClojureScript/React 与 WASM，服务端 Clojure/JVM，导出有单独服务。[Docs:arch][GH:render][Docs:self-host]
- **操作系统** 自托管的可核验路径以容器部署为主。[Docs:self-host]
- **Docker** Docker Hub 的 backend、frontend、exporter、mcp 公开仓库均查到 `2.20.0` 标签。[Docs:self-host]
- **GPU** 服务端官方容器路径未列专用 GPU 前置条件。浏览器图形支持与设备性能需要验证。[GH:render][Docs:self-host]
- **外部依赖** PostgreSQL、Valkey 等服务，加上实际部署选用的素材存储、邮件、身份系统或代理。[Docs:self-host]

资源效率暂评 3/5。Rust/Skia WASM 路径提供渲染架构证据。单页复杂度、多人延迟和导出吞吐均未实测。[GH:render][GH:changes]

## 上手体验

评分 4/5。浏览器试用和官方 Compose 提供两条清晰入口。部署时固定版本和镜像，先用小样验证编辑、重开、导出与恢复。已有实例升级 2.20.0 时，应核对旧存储变量、四个快照 RPC 新增的 `file-id` 要求和审计日志交接条件。官方 runbook 将手动大型库流程限定在特定规模和停机约束下。[GH][Docs:self-host][GH:release][GH:runbook]

## 代码质量

评分 4/5。以修改形状为例，前端事件产生可序列化的 redo/undo changes，共享 `process-changes` 在浏览器与 JVM 侧解释变更。`update-file` 检查编辑权限并按文件获取事务锁。符合条件的分组提交遇到变更错误时，源码可接受有效前缀并返回拒绝后缀。文件变更通过消息总线发通知，客户端的 `rebase-commits` 回撤待保存变更、应用远端变更并重放本地编辑。渲染器通过 WASM 消费形状状态，仓库有结构变更与 WASM 同步测试。[GH:changes][GH:render][GH:code]

上述流程读自固定的 `develop` 提交。本轮没有运行测试，也未核对每个内部细节已进入 2.20.0；跨端、存储和通知的故障边界仍值得实测。[GH:changes][GH:release]

## 可扩展性

评分 4/5。浏览器插件、访问令牌 API、webhook 和 MCP 分别面向交互、服务集成及 agent。在 MCP 的设计操作路径中，服务把任务交给已连接的工作区插件，再使用 Plugin API。仓库亦有直连后端的独立工具。远端可用 MCP key，也可在实例和客户端支持时使用 OAuth 签入。本地接入使用当前 Penpot 会话。自动化应先确认文件与页面，并以有限权限核对保存结果。[GH][Docs:MCP][GH:release]

## 文档质量

评分 4/5。用户、学习、自托管、架构、MCP 和贡献入口可分别查到。2.20.0 release 提供数据库迁移与 API 更新线索。实施时仍须把文档示例与本实例版本、配置和存储状态对齐。[GH][Docs:arch][Docs:self-host][Docs:MCP][GH:release][GH:runbook]

## 社区与成熟度

| 维度 | 评分 | 说明 |
|------|------|------|
| 社区活跃度 | 4/5 | 2026-12-15 快照 63,501 stars、4,564 forks，贡献者、社区和 PR 有活跃信号。GraphQL 记录 773 个 open issues、131 个 open PR。样本包括跨会话渲染、Inspect 本地化，属于公开报告。[GH:api][GH:community][GH:issues] |
| 成熟度 | 4/5 | 2015 年建仓，有连续稳定版本与正式自托管路径。2.20.0 的迁移与 API 变更和现有积压增加团队升级成本。[GH:api][GH:release][GH:runbook][GH:issues] |

## 安全与风险

评分 2/5。2026-12-15 查询项目 GHSA 得到 37 个公开公告，其中 4 个 critical、11 个 high。抽样包括跨租户文件导入访问问题（受影响范围 2.4.0–2.18.6，公告列修复 2.18.7/2.19.0）、缩略图文件读取问题（修复 2.18.6）和 SVG 清理的后续修复（2.19.1）。历史账户接管及 MCP 公告的 API 版本字段需要结合各自分支和组件核验。公告统计描述公开历史，实例暴露性须逐项核对镜像、组件和配置。[GH:advisories]

自托管试点应使用受支持的修补版本，限制分享和管理入口，逐项验证角色和插件、MCP 的权限，保护 token 并演练数据库和素材恢复。源仓库采用 MPL-2.0，分发修改过的覆盖文件时需遵守其文件级义务。README 单列付费 Enterprise 能力，采购或分发前应核对目标功能与许可。[GH][Docs:MCP][Docs:self-host][GH:advisories]

## 学习价值

可沿 `changes_builder.cljc` → `changes.cljs` → `files_update.clj` 追踪一次状态转移，观察 redo/undo 记录如何参与持久化、远端重放与渲染同步。再对照 FigCraft 的命令层和本地文档模型，比较两种编辑器如何安置撤销历史、协作排序和权限判断。[GH:changes][GH:render][GH:FigCraft]
