---
title: "FigCraft"
created: 2026-12-15
updated: 2026-12-15
type: repository-analysis
repo_url: "https://github.com/storytold/figcraft"
category: "work-tools/design-tools"
tags: ["design-tool", "prototyping", "rust", "local-first", "mcp", "wasm"]
previous_repo: ""
successor: ""
primary_language: "Rust"
license: "MIT OR Apache-2.0"
stars: 6040
forks: 2121
last_checked: 2026-12-15
last_verified: 2026-12-15
evidence: "Authenticated GitHub metadata, release assets and advisories plus pinned source and docs review. No build, GUI, import/export, MCP or collaboration smoke and no benchmark."
archived_reason: ""
docker_support: false  # No verified public prebuilt server image. Operator-built Compose is documented.
gpu_required: false
estimated_cpu: "No measured baseline. Main document rasterizer is CPU-based."
estimated_memory: "No measured baseline. Size against images, document complexity and undo history."
estimated_storage: "Local archives and assets plus snapshots/journal for hosted files."
status: active
ratings:
  capability: 3
  usability: 3
  performance: 3
  code_quality: 4
  documentation: 4
  community: 3
  maturity: 1
  extensibility: 4
  security: 3
  recommendation: 3
overall_score: 3.1
sources:
  - "[GH] https://github.com/storytold/figcraft/blob/2d6b9c4c4be8c007d4e0a33a925e64698662b64d/README.md · L76–84: best-effort .fig and public REST API file JSON; L251–254 and L297: preview collaboration and alpha; L299–319: default public server, uploads and TLS without end-to-end encryption."
  - "[GH:api] https://api.github.com/repos/storytold/figcraft · 2026-12-15: created_at=2026-10-09, default_branch=main, primary_language=Rust, stars=6040, forks=2121, archived=false, GitHub license API=Apache-2.0."
  - "[GH:community] https://api.github.com/repos/storytold/figcraft/community/profile and /contributors · 2026-12-15: community health=50, no CONTRIBUTING or code of conduct detected by profile, PR template present, multiple contributors with concentrated leading contributions."
  - "[GH:issues] https://github.com/storytold/figcraft/issues/3703 (Fill goes outside the shape), https://github.com/storytold/figcraft/issues/3722 (Close in Motion Layer Is Not Working), https://github.com/storytold/figcraft/pull/3721 (paste text properties, open at check). 2026-12-15 GraphQL: 166 open issues and 127 open PRs."
  - "[GH:release] https://github.com/storytold/figcraft/releases/tag/v0.20.0 · latest non-prerelease on 2026-12-15, published 2026-12-06 UTC. macOS, Linux, Windows, FreeBSD, Web ZIP, Linux server tarballs and Flatpak OCI metadata. Releases list also contains newer nightly prereleases, including 2026-12-14 UTC."
  - "[GH:advisories] https://api.github.com/repos/storytold/figcraft/security-advisories?per_page=100 · authenticated query returned [] on 2026-12-15."
  - "[Docs:arch] https://github.com/storytold/figcraft/blob/2d6b9c4c4be8c007d4e0a33a925e64698662b64d/docs/architecture.md · layers, CPU tiny-skia retained render, `engine`, `doc`, `collab`, `collab-net` and shells."
  - "[GH:code] https://github.com/storytold/figcraft/tree/2d6b9c4c4be8c007d4e0a33a925e64698662b64d · `Cargo.toml` (Rust 1.95, MIT OR Apache-2.0, common `craft-libs` pin), `LICENSE-MIT`, `LICENSE-APACHE`, `ATTRIBUTION.md`, `crates/doc/src/lib.rs` (`OrdMap`, `changed_ids`), `crates/engine/src/session/{exec,undo}.rs`, `xtask/src/layers.rs`, `.github/workflows/ci.yml`, and adjacent tests."
  - "[GH:collab] https://github.com/storytold/figcraft/tree/2d6b9c4c4be8c007d4e0a33a925e64698662b64d · `crates/collab/src/server.rs`, `crates/collab-net/src/hub.rs` (`receive`, `backend.changed`, `send_out`) and `apps/figcraft-server/src/store/{backend,journal}.rs`."
  - "[Docs:server] https://github.com/storytold/figcraft/blob/2d6b9c4c4be8c007d4e0a33a925e64698662b64d/docs/server.md · L9–15: no user accounts yet, share links for file access and server key for management; also snapshots/journal, loopback and reverse proxy. L947–979: operator-built Docker/Compose server image. `docs/releasing.md` at the same revision describes desktop Flatpak OCI packages."
  - "[Docs:MCP] https://github.com/storytold/figcraft/blob/2d6b9c4c4be8c007d4e0a33a925e64698662b64d/docs/mcp.md · headless and running-window stdio modes, explicit read/write roots, loopback/token handshake and launch/fallback behavior."
  - "[Docs:plugins] https://github.com/storytold/figcraft/blob/2d6b9c4c4be8c007d4e0a33a925e64698662b64d/docs/plugins.md · wasmi, host APIs/permissions, rollback, network grants; `crates/plugin/src/sandbox.rs` at the same revision shows import restrictions, fuel and memory caps."
  - "[Docs:Penpot] https://github.com/storytold/figcraft/blob/2d6b9c4c4be8c007d4e0a33a925e64698662b64d/docs/penpot.md · Penpot 2.x ZIP container `penpot/export-files` version 1, fonts and fidelity limits, and unsupported conversions reported in `warnings` (L22–23 and L65–86). Implementation in `crates/format/src/penpot.rs` and `crates/format/src/penpot/{export,export_tests}.rs`."
  - "[GH:Penpot] https://github.com/penpot/penpot · browser editing, team collaboration and official self-host option."
---

# FigCraft

> Rust 原生界面设计与原型编辑器，支持本地文件、命令式自动化和预览阶段的多人协作。
>
> **状态** `active` · **总分** 3.1/5 · **推荐度** 3/5

## 一句话总结

FigCraft 适合用本地文件做设计原型、用 CLI 或 agent 操作文档，以及研究 Rust 编辑器内核。项目仍处于 alpha，适合在副本上试用。[GH][Docs:MCP]

## 总体评价

FigCraft 自有文档模型、编辑器与渲染器。Figma `.fig` 和 REST 文件 JSON 是兼容输入，核心编辑、保存与自动化在 FigCraft 自己的运行时完成。仓库最值得读的是一条连续的状态流：UI 和 MCP 面向同一个命令层，编辑会话拥有文档和撤销本地状态，发布后协作服务为共享文件排序并持久化。项目说明中的 clean-room 是上游对开发方法的陈述。[GH][Docs:arch][GH:code][GH:collab]

## 推荐度：3/5

对使用 Rust 研究设计工具、生成可编辑 UI 样稿或探索本地 agent 工作流的人，建议先用已发布版本在样例和非关键文档上试用。两人协作、导入导出保真和持续保存需要独立验证。对于需要迁移团队权限、共享库或关键设计资产的用户，现阶段的账户模型与项目成熟度不足。[GH][GH:release][Docs:server][Docs:Penpot]

## 优势

1. 桌面编辑和 headless 自动化围绕同一文档模型及命令注册表，生成结果仍可打开编辑。[Docs:arch][Docs:MCP]
2. 本地 `.figcraft` 归档提供离线工作路径，桌面应用与协作服务器可分别使用。[GH][Docs:server]
3. 源码提供 Penpot 2.x ZIP 导入与导出路径，转换时可返回未支持内容的警告。[Docs:Penpot]
4. 公开文档区分 parity、预览功能和缺口，选型时可核对具体工作流。[GH][Docs:arch]

## 劣势

1. 当前仍是 alpha。公开 issue 样本覆盖路径填充和 Motion 编辑问题，实际缺陷频率未知。[GH][GH:issues]
2. 高保真迁移涉及字体、组件库、布局和原型语义。Penpot 导入目前保留字体引用，嵌入字体二进制会丢失。外部组件解析失败时可能降为独立图层。[Docs:Penpot]
3. 共享服务器的文件级权限围绕链接与管理密钥设计。账号、逐人授权和组织治理目前存在明显缺口。[Docs:server]

## 适合什么场景

- 单人离线原型、命令生成样稿、批量导出可交接的设计文件。
- 学习 Rust scene graph、结构共享、撤销与渲染失效。
- 用少量无敏感内容的样本比较 Penpot ZIP 转换质量。[Docs:Penpot]

## 不适合什么场景

- 把高价值设计系统、共享库和团队权限一次性切换到 alpha 编辑器。
- 要求 Figma 文件或 Penpot 项目双向无损往返，以及依赖原有插件的流程。[GH][Docs:Penpot][Docs:plugins]
- 直接对互联网开放协作服务并依赖细粒度账号治理。[Docs:server]

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|------|------|-----------|
| Penpot | 浏览器设计、原型和团队协作平台 | Penpot 以服务端文件、项目和成员为中心。FigCraft 可先离线编辑本机文档，需要时再发布到协作服务。[GH:Penpot][Docs:server] |

两篇条目均按同一 wiki 维度分析。此处比较产品与状态边界，实测互操作性待核验。

## 它能做什么

评分 3/5。README 和固定源码展示画板、自动布局、组件与变体、样式和变量、矢量编辑及原型等能力。自有格式负责后续编辑。Figma `.fig` 导入按 best effort 处理。Penpot 互操作覆盖文档所列的 2.x ZIP 格式和部分组件、token、布局与交互语义，测试源码包含转换回归用例，本轮未执行。多人协作处于 preview。[GH][Docs:arch][Docs:Penpot][Docs:server]

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|------|-----|------|------|------|
| 桌面或 headless | CPU 栅格化会随图层树、图片、效果和导出尺寸变化 | 未实测 | 本机归档及素材 | 固定源码采用 tiny-skia、局部重绘等设计。[Docs:arch] |
| 自建协作服务 | 并发、文件大小和磁盘写入须共同测量 | 未实测 | 文件快照、日志及备份 | 官方提供 Linux 服务器压缩包和自建容器入口。[Docs:server][GH:release] |

- **运行时** Rust，桌面 UI 走 egui。源码构建工具链下限见 workspace 的 Rust 1.95。[Docs:arch][GH:code]
- **操作系统** v0.20.0 资产覆盖 macOS、Windows、Linux、FreeBSD 和 Web ZIP。Web 端能力按发行版独立验收。[GH:release]
- **Docker** `docker_support` 记录是否核实官方公开发布的预构建服务端镜像，本轮取 `false`。官方提供 Dockerfile 和 Compose 本地构建流程，桌面应用另有 Flatpak OCI 分发。[Docs:server][GH:release]
- **GPU** 核心文档栅格化走 CPU。桌面呈现与浏览器的图形环境仍需按目标机器验证。[Docs:arch]
- **外部依赖** 离线编辑可用本地素材和字体。协作部署另需持久化目录，跨信任网络时在前方配置 TLS 反向代理。[GH][Docs:server]

资源效率暂评 3/5。结构共享、局部重绘与快照压缩值得验证，现有静态证据无法量化首次打开、持续交互或多人时延。[Docs:arch][GH:collab]

## 上手体验

评分 3/5。先从 release 选对应平台的安装包，打开仓库示例，确认编辑、保存、重开和导出。需要脚本时可走 CLI。窗口 MCP 还需要用户启用控制并配置读写根目录。headless 与窗口路由及窗口关闭后的行为应按实际配置确认。[GH][GH:release][Docs:MCP]

## 代码质量

评分 4/5。`Document` 用 `imbl::OrdMap` 保存节点，`changed_ids` 从结构共享的前后状态取差异。`Session::execute` 在编辑路径执行命令并处理 undo、拒绝与恢复。`undo.rs` 还管理交互预览和提交，适合跟踪一次拖动何时形成撤销项。文档给出了层级检查入口，仓库有 CI 与转换回归代码。共用 `craft-libs` 版本固定，升级需同时检查多个共用子系统。本轮未运行源码测试。[Docs:arch][GH:code][Docs:Penpot]

协作链中，hub 调用每文件的 `Server::receive`，将改变交给存储后端，再在 `send_out` 先 flush 后发送，文件恢复读取快照和日志。该顺序是源码设计，崩溃、断线与磁盘写入故障后的外部行为仍需故障注入验证。[GH:collab][Docs:server]

## 可扩展性

评分 4/5。CLI、MCP、窗口控制与 WASM 插件提供不同接入方式，复用命令层。插件有 manifest 许可和命令范围，可加自有面板、widget，并经宿主代理请求声明的网络主机。它使用 FigCraft 自己的接口，现有 Figma 或 Penpot 插件需要移植。[Docs:arch][Docs:plugins][Docs:MCP]

## 文档质量

评分 4/5。主 README 有样例和安装入口，架构、MCP、插件、服务器和 Penpot 交换分篇说明。部署和格式支持可查到具体限制。架构页各模块体量带有历史时间戳，评估当前体量应重新统计。跨平台稳定性、可重复的大文件测试与团队迁移保证仍需补证。[GH][Docs:arch][Docs:MCP][Docs:server][Docs:Penpot]

## 社区与成熟度

| 维度 | 评分 | 说明 |
|------|------|------|
| 社区活跃度 | 3/5 | 2026-12-15 快照 6,040 stars、2,121 forks，贡献与 PR 有活跃信号，核心贡献较集中，社区规范检查存在缺项。同次 GraphQL 查询显示 166 个 open issues、127 个 open PR。[GH:api][GH:community][GH:issues] |
| 成熟度 | 1/5 | README 明示 alpha，正式发布通道的 v0.20.0 与更新的 nightly 并行，产品稳定性仍受保真和协作治理限制。[GH][GH:release][Docs:server] |

## 安全与风险

评分 3/5。GitHub 项目 advisory 端点本次返回空列表。源码或文档可见本地 MCP 目录约束、窗口控制认证及 wasmi 插件 fuel、内存和宿主权限限制。插件获授权后可经宿主网络请求，控制目录也不是进程级隔离。未做授权路径或恶意文档的动态测试。[GH:advisories][Docs:MCP][Docs:plugins]

在线分享会把文档上传到服务器。官方公共默认服务器路径与自建选项均有说明，连接加密而非端到端加密。公开或泄露的链接按其权限授予文件访问。试用时宜使用隔离目录、非敏感文件和明确受控的服务器，按需撤销链接。[GH][Docs:server]

仓库 workspace 声明 `MIT OR Apache-2.0` 并有两份许可证文本，GitHub API 只识别 `Apache-2.0`。再分发时应另核对第三方素材与依赖的归属及义务。[GH:api][GH:code]

## 学习价值

建议从一次 `node` 编辑跟到撤销和渲染差异，再读相同操作进入多人房间后的确认路径。读 `crates/format/src/penpot.rs` 和转换测试还能观察跨编辑器转换的三种处理方式：可直接映射的属性、保留作往返的源元数据、必须向用户提示的近似或降级。[GH:code][GH:collab][Docs:Penpot]
